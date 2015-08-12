Gary configured the FL, ML and NWSC weather stations to fork their UDP packets to chords.fl-ext.ucar.edu.
This happens on the digikey serial-to-network devices.

The *udp_forwarder* is running on chords.fl-ext.ucar.edu, and translates the datagrams to http: GETs, 
which are sent to chords.dyndns.org. The process is currently running via *nohup*, on the martinc account:

    nohup ./udp_forwarder.rb -v -c ncar_wx.json &

This needs to be refactored to run as a startup service.