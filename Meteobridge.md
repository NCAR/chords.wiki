Meteobridge is the internet appliance used by Charlie's wx station to capture data from the AccuRite sensor and relay it to other services. It has the capability of sending http messages. See [Push Services](http://www.meteobridge.com/wiki/index.php/Push_Services) and  [Templates] (http://www.meteobridge.com/wiki/index.php/Templates)

A typical URL specification would be:

`http://192.168.0.43:3000/measurement?time=[YYYY]:[MM]:[DD]T[hh]:[mm]:[ss],wind=[wind0wind-act],tdry=[th0temp-act],dewpt=[th0dew-act],rainrate=[rain0rate-act],raintotal=[rain0total-act]`
