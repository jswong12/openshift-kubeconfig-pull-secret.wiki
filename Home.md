# Adding a Pull Secret to OpenShift .kube Directory For Local Helm Charts

The ~/.kube directory typically contains the kubeconfig file for accessing a Kubernetes cluster but is not intended to hold image pull secrets directly. However, you can work around this limitation by setting up your pull secrets in a way that Kubernetes or OpenShift can access them while keeping them in your local .kube directory.

* The pull secret itself doesn’t go directly in the kubeconfig file. Instead, Kubernetes and OpenShift use the imagePullSecrets associated with service accounts in the namespace where your Helm chart is deployed to authenticate and pull images.
* Make sure the kubeconfig you are using has access to the namespace with the secret.

## 1. Create a Pull Secret.
Generate a pull secret JSON file that contains your credentials for the private registry
```
oc registry login --to=.dockerconfigjson
```
## 2. Store the Pull Secret in the .kube Directory
```
cp /path/to/.dockerconfigjson ~/.kube/my-pull-secret.json
```
## 3. Create a Kubernetes Secret Using the File in .kube
Once you have your pull secret stored in .kube, create a Kubernetes secret using that file. You’ll need to do this step manually in each namespace where you need access to the private registry:
```
oc create secret generic my-pull-secret \
  --from-file=.dockerconfigjson=~/.kube/my-pull-secret.json \
  --type=kubernetes.io/dockerconfigjson -n <your-namespace>
```
## 4. Patch the Service Account to use the Pull Secret
Attach the pull secret to the default service account in your namespace. This allows OpenShift to use the pull secret automatically for pulling images.
```
oc patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "my-pull-secret"}]}' -n <your-namespace>
```
## 5. Verify Access to Private Images
Verify the pull secret is correctly configured by running a test pod that pulls an image from the private registry in the target namespace.
```
oc run test-pod --image=<private-registry>/test-image:latest -n <your-namespace> \
--restart=Never --image-pull-policy=Always
```
## 6. Update the Helm Chart to use the correct namespace
```
helm install my-chart ./my-chart-directory --namespace <your-namespace>
```
## 7. Verify Helm Chart deployment with the private registry
The Helm chart should now pull images using the credentials provided in the pull secret associated with the service account. Helm itself doesn’t directly interact with the pull secret; instead, it creates resources (such as pods) that Kubernetes will attempt to pull images for. Kubernetes will automatically use the configured imagePullSecrets in the specified namespace.
## 8. Passing the Pull Secret as a Helm value
If your Helm chart explicitly expects a value for imagePullSecrets, you can pass the pull secret in your Helm install command:
```
helm install my-chart ./my-chart-directory --namespace <your-namespace> \
  --set imagePullSecrets[0].name=my-pull-secret
```
## 9. Summary
This method allows your local Helm charts to deploy and pull images from a private registry as long as:
* The target namespace has a pull secret configured.
* The Helm chart is deployed in the namespace where the pull secret is accessible.