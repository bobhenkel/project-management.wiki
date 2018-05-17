1. Create GKE cluster. Currently this is manual via console, but will be converted to a codified terraform process.
2. Create namespace kube-tools.
3. Create buildkite-agent secret in kube-tools.  This can be converted to a sealed secret in future.
4. Install buildkite-agent into kube-tools.
5. From this point on all changes should go through CI.