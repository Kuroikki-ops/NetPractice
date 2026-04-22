*This project has been created as part of the 42 curriculum by diespino*

# NetPractice

## Description

This project focuses on understanding how small-scale networks work and how they are configured through a series of training exercises involving **TCP/IP**, **subnet masks**, **default gateways**, **routers**, **switches**, and more.

Each training consists of a set of devices that may belong to the same network. These devices can be connected through routers, switches, or directly to each other. The goal is to fill in the missing fields so that the network becomes fully functional.

---

## Instructions

### Download and Execution

To use the training tool, you first need to download the file `net_practice.1.9.tgz`and extract it. Then, simply run `run.sh` from your terminal:

```bash
tar -xzf net_practice.1.9.tgz
cd net_practice
./run.sh
```

### Usage

The script will launch a local server and open your web browser to the dedicated page. In this interface, you can enter your **username** and choose between `training` or `evaluation`:

 - **Training**: You can complete all 10 exercises without any time limit and repeat them as many times as you want.

 - **Evaluation**: You will be given 3 random exercises selected from the last 4 levels (6–10) and must be completed within 15 minutes. If is needed, you can use a calculator. 

For each level, a network diagram will be displayed. At the top of the window, you will see one or more objectives that you must achieve by filling in the blank fields. Also there are three buttons you can use: 

1. [Check again] - Verifies whether your configuration is correct.
2. [Get my config] - Downloads your configuration (required for submission).
3. [Next level] - Proceeds to the next level.

*The third button will only appear after successfully completing the level*

At the bottom right of the page, you will find the network logs. These logs can help you understand why your configuration is incorrect and where it is failing.

### Submission

Once all levels are completed and you have obtained all configuration files (one per level), you must upload them to your Git repository with a README file. Make sure all files are correctly named and placed in the root of the repository.

---

## Resources

### TCP/IP addressing
https://www.fortinet.com/lat/resources/cyberglossary/tcp-ip
https://www.ibm.com/docs/es/aix/7.3.0?topic=protocol-tcpip-protocols

### Subnet Masking
https://nordvpn.com/es/blog/mascara-de-subred/?srsltid=AfmBOopamDEDtd3BUeKTX5h-Vjblxp8HxWptvbcevhCBM460QtoEyUtF
https://www.xataka.com/basics/mascara-subred-que-sirve

### Default Geteway
https://ccnadesdecero.es/que-es-gateway/
https://www.youtube.com/watch?v=PVZMBctRssA

### Routers and Switches
https://www.geyma.com/blog/diferencia-router-switch/
https://www.cisco.com/c/es_mx/solutions/small-business/resource-center/networking/network-switch-vs-router.html

### OSI Layers
https://es.wikipedia.org/wiki/Modelo_OSI

### Private Address and Public Address
https://es.digi.com/blog/post/private-network-vs-public-network
https://www.ibm.com/docs/es/networkmanager/4.2.0?topic=translation-private-address-ranges

### IP Calculator
https://jodies.de/ipcalc
https://aprendaredes.com/cgi-bin/ipcalc/ipcalc_cgi1

### AI Usage

ChatGPT and Claude were used as research aids during the project, in accordance with the AI guidelines of the subject. Their usage included:

- **Resource research** - identifying relevant documentation, tutorials, and references to better understand the concepts involved in the project.

All AI-generated suggestions were carefully reviewed, tested, and validated using the resources listed above.
