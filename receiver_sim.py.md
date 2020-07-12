## receiver_sim.py

### def wr_xml(DOA_res_fd, station_id, freq, location, heading, doa, conf, pwr)
Generates the XML output data.
* DOA_res_fd
    - XML output file descriptor. 

* station_id
    - string, Name of the RDF station.

* freq
    - float, Frequency of the transmitter

* location
    - tuple, latitude and longitude of the RDF station

* heading
    - float, heading of the RDF station

* doa
    - LOB detected by the RDF station

* conf
    - Receiver confidence of the LOB

* pwr
    - SNR of the received signal.


### def pathloss(distance)
Calculates the pathloss of the transmitted signal based on distance from the receiver. Returns SNR.

* distance
    - float, distance between receiver and transmitter in meters.

### def rx(station_id, DOA_res_fd, rx_location, freq, tx_location, heading=0)
Calculates LOB and preps data for wr_xml.

* station_id
    - string, Name of the RDF station.

* DOA_res_fd
    - XML output file descriptor. 

* rx_location
    - tuple, latitude and longitude of the RDF station

* freq
    - float, Frequency of the transmitter

* tx_location
    - tuple, latitude and longitude of the transmitter

* heading
    - float, heading of the RDF station, defaults to 0
