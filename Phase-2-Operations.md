# CAEN low voltage power supply

* The crate is managed by the web-based tool HiVoCS
* ip address 192.168.192.150 
* Currently it is accessible from emphatic-daq-09

## Setup instructions
1. Login to emphatic-daq-09: `ssh -J emexp@ftbf-mc7-gw01.fnal.gov emexp@emphatic-daq-09.fnal.gov -L 9446:localhost:443 `
2. To avoid conflicts with `emdaq` user (used for DAQ), log in using `emexp` user
3. In a web browser, open `https://localhost:9446/`
4. Log in to the VNC with the `emexp` user (make sure the VNC port is up)
5. From the VNC, open Chromium and type 192.168.192.150 
6. For credentials, refer to [7507](https://dbweb1.fnal.gov:8443/ECL/emphatic/E/show?e=7507)

<img width="1500" height="514" alt="Screenshot 2026-02-10 at 12 26 57" src="https://github.com/user-attachments/assets/5e532c5b-93dd-4357-8d45-3a3ba13db0ea" />


## Ramp up instructions:
- Channels can be ramped up via ssh
- Login to emphatic-daq-09: `ssh -J emexp@ftbf-mc7-gw01.fnal.gov emexp@emphatic-daq-09.fnal.gov
- ssh emphatic@192.168.192.150
- For credentials, refer to [7507](https://dbweb1.fnal.gov:8443/ECL/emphatic/E/show?e=7507)
- A menu will pop-up
<img width="907" height="343" alt="Screenshot 2026-02-10 at 12 09 16" src="https://github.com/user-attachments/assets/2d118c73-4c53-4577-a548-5571ebba2815" />

- Navigate to Main->Channels
- Use arrows/space/enter to set up voltage values and ramp up/down.





