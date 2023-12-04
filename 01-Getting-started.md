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

# Downloading vCluster data
**Note:** The development of this section is still ongoing. Keep in mind that unexpected behaviours and / or errors may occur! Should you encounter any problems, please contact Prof. Dr. Johannes Ebke.  

When downloading the vCluster data, a tar-archive containing the data of all mounted persistent-volume-claims inside the vCluster is created. No existing or mounted persistent-volume-claims will result in an empty archive.

# Putting vClusters to sleep and waking them up
**Note:** The development of this section is still ongoing. Keep in mind that unexpected behaviours and / or errors may occur! Should you encounter any problems, please contact Prof. Dr. Johannes Ebke.
## Sleeping vClusters
When you put a vCluster to sleep, all pods get terminated, including the k3s-pod that runs the virtual Kubernetes cluster. In this suspended state, the vCluster can not be interacted with and is essentially "Asleep". This can be useful for blocking access to services running in your vCluster without needing to delete and rebuild it.  
**Keep in mind**: Pods that are created directly in the vCluster, without being managed by Deployments, Daemon-, Replica-, or Stateful-Sets, will be lost and won't be recreated on wake-up!

## Waking up a vCluster
Waking a vCluster reinstates the k3s-pod, which in turn leads to Deployments, Daemon-, Replica- and Stateful-Sets recreating the corresponding pods.
