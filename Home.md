```
oc adm new-project openshift-metrics-node-exporter --node-selector='region=infra'
oc project openshift-metrics-node-exporter
oc create -f https://raw.githubusercontent.com/openshift/origin/master/examples/prometheus/node-exporter.yaml -n openshift-metrics-node-exporter
oc adm policy add-scc-to-user -z prometheus-node-exporter -n openshift-metrics-node-exporter hostaccess
```
```
git clone https://github.com/mrsiano/grafana-ocp # changes made to grafana-ocp.yaml and grafana.yaml for image location.
cd grafana-ocp
./setup-grafana.sh -n ocp-datasource -p openshift-metrics true # datasource must be same in the payload.

oc adm pod-network join-projects --to=grafana openshift-metrics
```
```
oc sa get-token management-admin -n management-infra
```


```
cat <<EOF >payload
{
"name": "ocp-datasource",
"type": "prometheus",
"typeLogoUrl": "",
"access": "proxy",
"url": "https://$(oc get route prometheus -n openshift-metrics -o jsonpath='{.spec.host}' )",
"basicAuth": false,
"withCredentials": false,
"jsonData": {
    "tlsSkipVerify":true
},
"secureJsonData": {
    "httpHeaderName1":"Authorization",
    "httpHeaderValue1":"Bearer $( oc sa get-token management-admin  -n management-infra )"
}
}
EOF



grafana_host="https://$( oc get route grafana -o jsonpath='{.spec.host}' )"
curl --insecure -H "Content-Type: application/json" -u admin:admin "${grafana_host}/api/datasources" -X POST -d "@payload"

[root@ocpmaster01 grafana-ocp]# grafana_host="https://$( oc get route grafana -o jsonpath='{.spec.host}' )"
[root@ocpmaster01 grafana-ocp]# curl --insecure -H "Content-Type: application/json" -u admin:admin "${grafana_host}/api/datasources" -X POST -d "@payload"
{"datasource":{"id":1,"orgId":1,"name":"ocp-datasource","type":"prometheus","typeLogoUrl":"","access":"proxy","url":"https://prometheus-openshift-metrics.capps.uprising.net","password":"","user":"","database":"","basicAuth":false,"basicAuthUser":"","basicAuthPassword":"","withCredentials":false,"isDefault":false,"jsonData":{"tlsSkipVerify":true},"secureJsonFields":{"httpHeaderName1":true,"httpHeaderValue1":true},"version":1,"readOnly":false},"id":1,"message":"Datasource added","name":"ocp-datasource"}
```
