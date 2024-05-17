Gather/update information:
```
Get and store fdsn networks registry from https://www.fdsn.org/ws/networks/1/query
For each of the above networks with doi:
    get and store datacite information from https://api.datacite.org/application/vnd.datacite.datacite+json/{doi}
Get and store fdsn datacenters registry from https://www.fdsn.org/ws/datacenters/1/query
For each of the above eida datacenters:
    get and store StationXMLs of all networks from https://{datacenter_url}/fdsnws/station/1/query?level=network
Get and store eida routing registry from https://www.orfeus-eu.org/eidaws/routing/1/query?format=json
```

Running tests:
```
For each fdsn network stored:
    find if it exists in routing registry (if it exists multiple times then get record with greatest priority)
    try to link with StationXML networks
    make a new record in consistency table and check consistency of information
For each StationXML network which was not linked in the above step:
    find if it exists in routing registry (if it exists multiple times then get record with greatest priority)
    make a new record in consistency table
For each network in eida routing which was not linked before:
    make a new record in consistency table
```