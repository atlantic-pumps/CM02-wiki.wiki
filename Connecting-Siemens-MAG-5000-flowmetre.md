The CM02 card to use is the FlowP-B card (flow pulse version B). This works by counting pulses from the flow meter, by default 100L (0.1m3) per pulse. The pulse must be more than 50 milliseconds long if you purchased your card before September 2024, or more than 25 milliseconds long if purchased since. This setting can be edited on the flow meter, by default the MAG 5000 is set to 66 milliseconds so will work "out of the box".

The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf), and the wiring instructions start on page 38.

### 24V version (11 to 30V DC/11 to 24V AC)
* Flow meter terminal 1 connect to positive (+)
* Flow meter terminal 2 connect to negative (-)
* Flow meter earth/ground connect to earth/ground

### 230V version (115 to 230V AC)
* Flow meter terminal L1 connect to line (live) (brown)
* Flow meter terminal N connect to neutral (blue)
* Flow meter terminal earth/ground connect to earth/ground

### Signal connections for either of the above
1. Flow meter terminal 56 connect to FlowP-B terminal S
2. Flow meter terminal 57 connect to FlowP-B terminal R


![Siemens MAG 5000](https://assets.new.siemens.com/siemens/assets/api/uuid:a8f6079e-d83f-47fd-b36d-692fa7a1a66a/width:2000/quality:high/p-sf01-xx-04297v.jpg)![Siemens MAG 5000 wiring](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSJzKc9qZlQRxy1zUop616FJhZ-VIlzpCes5Q&s)
![CM02 FlowP-B Card](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag8000/FlowP-B.jpg)