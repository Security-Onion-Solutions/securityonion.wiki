Pulling PCAP in Hybrid Hunter is a manual process as we work on the API. To pull PCAP you can query Stenographer to get what you are looking for in the mean time. It will require a little BPF knowledge but is actually pretty simple to use.

# Searching and Saving PCAP in 1.0.3 and 1.0.4

To search PCAP directly you must ssh to the sensor and use the following examples:

`sudo docker exec -it so-steno stenoread 'before 2018-11-24T01:58:00Z and after 2018-11-23T23:50:00Z' 'port 80 and host 192.168.140.20' -n -XXX `

To save in **1.0.3**: 
`sudo docker exec -it so-steno stenoread 'before 2018-11-24T01:58:00Z and after 2018-11-23T23:50:00Z' 'port 80 and host 192.168.2.20' -w /tmp/somepcap.pcap`

To save in **1.0.4**:
`sudo docker exec -it so-steno stenoread 'before 2018-11-24T01:58:00Z and after 2018-11-23T23:50:00Z' 'port 80 and host 192.168.2.20' -w /nsm/pcapout/somepcap.pcap`

Notice that it is now not required to save the PCAP to a separate file in order to review it. This is handy when you are spot checking something that you think could be a false positive and not waste disk space on a duplicate copy of the session. Also note that this will return much faster if you narrow down to a specific timespan. 