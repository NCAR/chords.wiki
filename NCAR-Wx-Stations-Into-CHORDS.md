Gary configured the FL, ML and NWSC weather stations to fork their UDP packets to chords.fl-ext.ucar.edu.
This happens on the digikey serial-to-network devices.

The *udp_forwarder* is running on chords.fl-ext.ucar.edu, and translates the datagrams to http: GETs, 
which are sent to chords.dyndns.org. The process is managed by *systemd*.

## Systemd Configuration
*chords_udp_forwarder* is configured  in */usr/lib/systemd/system/chords_udp_forwarder.service*:

    #
    # Systemd unit description for managing the CHORDS udp_forwarder.
    #
    # When you make a change to a service file:
    #  systemctl daemon-reload
    #
    # To enable and start:
    #  systemctl enable chords_udp_forwarder
    #  systemctl start  chords_udp_forwarder
    #
    # Here's how to see your log files:
    #  since the last boot:
    #    journalctl -b -0 _SYSTEMD_UNIT=chords_udp_forwarder.service
    #  To "follow" the log messages add a -f  (like tail -f):
    #    journalctl -f _SYSTEMD_UNIT=chords_udp_forwarder.service
    #
    [Unit]
    Description=CHORDS UDP Forwarder

    [Service]
    Type=simple
    ExecStart=/usr/local/src/chords_testbed/bin/udp_forwarder/udp_forwarder.rb -v -c \
       /usr/local/src/chords_testbed/bin/udp_forwarder/ncar_wx.json
    Restart=always
    RestartSec=10

    [Install]
    WantedBy=multi-user.target

