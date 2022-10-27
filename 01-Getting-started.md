# Create vcluster
1. Navigate to the vcluster page: https://kube.cs.hm.edu/vcluster
2. Push the button with the plus icon. The sidebar for creating a vcluster will open
3. Enter a name in the form and click on create

**Note:** Even though the entered name is displayed in the vcluster table, the actual name of the created vcluster contains the username as a prefix: \<username\>-\<entered name\>. This allows the user to choose a name freely. 

# Connect to vcluster
**Note**: You must be in eduVPN in order to work with vclusters and `kubectl` must be installed.

1. Open kubeconfig modal by clicking on the action button and then on connect.
2. Click on the displayed download button to download the kubeconfig file.

### Set vcluster as default Kubernetes cluster
To permanently set the vcluster as the default Kubernetes cluster on your machine, you need to move the kubeconfig file to `~/.kube/config` \
Example command: 
```
mv ~/Downloads/kubeconfig.yaml ~/.kube/config
```

### Temporally connect to vcluster
To temporally run commands on the vcluster, you need to set the `KUBECONFIG` environment variable:
```
export KUBECONFIG=~/Downloads/kubeconfig.yaml
```