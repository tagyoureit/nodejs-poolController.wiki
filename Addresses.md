# Addresses for the Pentair pool system

All messages on the Pentair bus have both a source and a destination bit.

Number | Description
--- | ---
2,16 | Chlorinator (uses a different packet format: `16,2,...,16,3`)
15 | Broadcast
16 | Pool controller / OCP (EasyTouch, IntelliTouch, IntelliCenter)
32 | Remote wired controller
33 | njsPC / application address (configurable)
34 | Remote wireless controller (ScreenLogic)
36 | IntelliCenter Wireless Panel (WCP)
96 | Pump 1
97 | Pump 2
98 | Pump 3
99 | Pump 4
100 | Pump 5
101 | Pump 6
102 | Pump 7
103 | Pump 8
104 | Pump 9
105 | Pump 10
106 | Pump 11
107 | Pump 12
108 | Pump 13
109 | Pump 14
110 | Pump 15
111 | Pump 16
144 | IntelliChem

Other known addresses:
- 31, 33: Spa side remotes
- 36: IntelliCenter wireless indoor panel
