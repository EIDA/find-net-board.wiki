# Database schema proposition

![image](https://github.com/EIDA/find-net-board/assets/1147747/7d889672-a151-4379-a8cb-423212ae8e79)

## Networks

Contains the information that can be fetched from the official FDSN registry.

We only need the code, the start and end date and the DOI referenced there. DOI and enddate can be empty.

## Datacenters

List of datacenters referenced at FDSN in the data center registry: https://www.fdsn.org/datacenters/help/#web-service-api

While fetching the information, we need also the list of datasets whith their priority.

Fetching the datasets and making links to existing networks is done using the routing table. We store the priority in the table.

## Datacite

For each network with a DOI, we fetch datacite metadata and store a list of licences as an array or a plain string.
We also need to store the date where data is made available.
It would also make sense to store the distributor of the data and see if we can link to a datacenter.

## StationXML

For each network, there is a stationXML entry. We want to store the information in the <Identifier/> markup.

## Tests

A test is the consistency information for a given network. Each attribute of a test correspond to one consistency check.

# To be discussed

Making the tool completely versionnable would make it complex and difficult to maintain.

Maybe we could only keep history of test results. 
