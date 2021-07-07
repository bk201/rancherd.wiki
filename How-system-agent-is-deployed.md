1. rancherd creates `clusters.provisioning.cattle.io` resource `local` which is [watched by rancher](https://github.com/rancher/rancher/blob/cf5a75f61b6117187c30e0ee5fc5352ca720d9d7/pkg/controllers/provisioningv2/rke2/managesystemagent/managesystemagent.go#L38-L55).
   - rancher installs `system-upgrade-controller` chart. suc is provisioned and it watches `plan` resources
   - rancher creates `plan` resource `system-agent-upgrader`, suc see the plan and pulls `ibuildthecloud/suc` image (can be customized) on cluster nodes. The image is then run on nodes to:
     - install [system-agent](https://github.com/rancher/system-agent) and setup configs
     - enable and start rancher-system-agent systemd service