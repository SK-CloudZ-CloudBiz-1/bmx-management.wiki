
[[CLI Command]]

## To get IP address of VM in CF -Detail
1. Set environment CF_TRACE=true
2. cf app kerol-fw-prd

## To get IP address of VM in CF
1. cf app <app_name> --guid
2. Copy guid
2. cf curl /v2/apps/<guid>/stats

