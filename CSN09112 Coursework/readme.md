# CSN09112 Coursework

# Lab environment

## Network topology 

to start this i have used the labs we had in the course to set up the base network with some adjustments to match the network specifications for the course work as shown below  
<img width="1629" height="544" alt="Screenshot 2026-12-14 192424" src="https://github.com/user-attachments/assets/3d6072de-7d70-4327-9e1e-7f5ea7607a93" />

this is the reference image i used for this setup 
<img width="1810" height="981" alt="image" src="https://github.com/user-attachments/assets/d675ca43-097f-47fd-b53c-a990b2203990" />



## System configuration

these are the setup for my pfsense firewall

<img width="811" height="445" alt="04-pfSense-LAN-rules" src="https://github.com/user-attachments/assets/43dc052e-9e5b-4e58-9e1e-92960cf24ca0" />

<img width="780" height="371" alt="05-pfSense-OPT1-rules" src="https://github.com/user-attachments/assets/f8ece9c7-22b5-4da5-b6b6-50b67f10224c" />

the config of the ubuntu device

<img width="617" height="401" alt="image" src="https://github.com/user-attachments/assets/3c0b5081-7a3a-4063-8493-c3701895c579" />

the config of the windows 7
<img width="795" height="407" alt="02-Windows-DMZ-ipconfig" src="https://github.com/user-attachments/assets/dfd88688-e0f8-411c-86f2-039270735b94" />

the kali public config

<img width="735" height="461" alt="image" src="https://github.com/user-attachments/assets/6b1f5268-5c84-46d2-b7c2-c140d9584498" />


## Tools and software

i installed snort on the windows 7 device
<img width="725" height="360" alt="06-Windows-interfaces" src="https://github.com/user-attachments/assets/6bfb771f-9243-44c2-830c-e046168f2ff7" />

i installed snort on the ubuntu device

<img width="1544" height="679" alt="Screenshot 2026-12-14 201504" src="https://github.com/user-attachments/assets/7a3688c6-b651-467a-ad3d-0ad2c853771b" />

i used wireshark on the ubuntu device 

<img width="1090" height="624" alt="image" src="https://github.com/user-attachments/assets/1d7f1b1c-7c1d-4111-a6b8-f38a4c3e1f45" />


i used wireshark on the windows 7 device

<img width="834" height="593" alt="image" src="https://github.com/user-attachments/assets/d69d9753-40c5-4626-a74d-30e2f4fb6e6a" />



## Investigation methods

i captured packets sent between the controler and the bot

<img width="1154" height="572" alt="Screenshot 2026-12-16 173929" src="https://github.com/user-attachments/assets/e609118e-9e85-4f71-96c2-5f0fe764a9ee" />

and i used snort to detect the packets from the hosts

<img width="861" height="492" alt="Screenshot 2026-12-14 203428" src="https://github.com/user-attachments/assets/9d132837-35bf-43ac-8efb-ff1c6bb4c11c" />

<img width="751" height="504" alt="Screenshot 2026-12-14 221348" src="https://github.com/user-attachments/assets/2f8244cd-0785-4dc5-a1c1-2b7c3725d47d" />



# Botnet analysis 

## Botnet components review

this is the file of the botnet and controller suplied as the corsework 

<img width="734" height="431" alt="image" src="https://github.com/user-attachments/assets/ca968a6c-440d-4d05-9b71-151897837037" />

the bot running on windows 7

<img width="642" height="146" alt="image" src="https://github.com/user-attachments/assets/08256669-4655-45a9-8f7e-1a7a701cd03f" />

the controller running on ubuntu 

<img width="498" height="183" alt="image" src="https://github.com/user-attachments/assets/160c53dc-10cd-4501-8643-e3cabc82931c" />


the bot and controller both running on ubuntu 

<img width="591" height="760" alt="Screenshot 2026-12-16 153309" src="https://github.com/user-attachments/assets/312ef0cd-b7af-4923-9658-7b4f1595164d" />


## Dynamic analysis

task manger on widows 

<img width="388" height="372" alt="image" src="https://github.com/user-attachments/assets/28970c0e-e2de-4533-8043-3557c8388383" />

after the bot

<img width="382" height="378" alt="image" src="https://github.com/user-attachments/assets/10bc9430-7185-44db-85bd-1e53eb7c3d3e" />


prosses monitor on ubuntu 


this is before the controller is active 

<img width="573" height="369" alt="image" src="https://github.com/user-attachments/assets/9196faba-97f2-473e-af82-09500056ef03" />

this is after the controller is active 

<img width="564" height="323" alt="image" src="https://github.com/user-attachments/assets/8b326c70-fde4-4c5e-a4c0-57b39492a3b7" />

this shows the wireshark softwere capturing packets 

<img width="1154" height="572" alt="01-Wireshark-Ubuntu-loopback" src="https://github.com/user-attachments/assets/69975b9d-df10-4e53-bda3-34941d5df524" />


## Network connection analysis

this shows the wireshark softwere capturing packets and examening tcp conections based on ports

<img width="1154" height="572" alt="01-Wireshark-Ubuntu-loopback" src="https://github.com/user-attachments/assets/69975b9d-df10-4e53-bda3-34941d5df524" />

## Traffic analysis 

i received these packets as showen in the previous sections and used them to assess the information they have 

<img width="1154" height="572" alt="01-Wireshark-Ubuntu-loopback" src="https://github.com/user-attachments/assets/69975b9d-df10-4e53-bda3-34941d5df524" />

## Response analysis 
i found these files in the TCP stream when analyising them
<img width="689" height="216" alt="02-TCP-stream" src="https://github.com/user-attachments/assets/e7d75cb2-a97a-42fb-9f1f-fd0feaa47343" />

<img width="689" height="216" alt="03-TCP-stream" src="https://github.com/user-attachments/assets/47943a1e-d688-42a2-bf35-593c2583126d" />

<img width="683" height="197" alt="04-TCP-stream" src="https://github.com/user-attachments/assets/04298325-d664-48b4-82d3-8ed6f95c638f" />

## Encoded and encrypted traffic

i found some imbedded files and encrypted traffic when investigating the network

Ubuntu 
<img width="723" height="421" alt="06-Stream-detail" src="https://github.com/user-attachments/assets/5bba348c-9cd2-4df8-91fd-d76ab3c58613" />

<img width="638" height="215" alt="07-Stream-detail" src="https://github.com/user-attachments/assets/ea3be051-9391-46cf-a853-44ef4d63a433" />

<img width="683" height="197" alt="08-Stream-detail" src="https://github.com/user-attachments/assets/51ee59b7-e60a-42fd-bc63-4199cc8b58cc" />

<img width="689" height="216" alt="09-Stream-detail" src="https://github.com/user-attachments/assets/344150a7-b1c3-407b-86ac-c9d63c95349b" />

windows 7

<img width="552" height="456" alt="Screenshot 2026-12-17 144251" src="https://github.com/user-attachments/assets/e4f94d5b-6017-43ab-a133-a225f43028d5" />

i then decoded the base64 that showed a GIF file

<img width="1001" height="657" alt="Screenshot 2026-12-17 160941" src="https://github.com/user-attachments/assets/fe8848ea-5949-4312-aa56-ee8a7439a57a" /> 

then filtered it into a type of file to make it clearthat it was a GIF

<img width="981" height="700" alt="Screenshot 2026-12-17 161125" src="https://github.com/user-attachments/assets/b86a68df-07e6-4725-9649-49796763ad8c" />

and the conformation of the GIF file in the ubuntu machine 

<img width="555" height="85" alt="Screenshot 2026-12-17 162607" src="https://github.com/user-attachments/assets/fb1c3cf0-54f4-40d7-95fb-7c92ca37a42a" />

the morse code i discovered spells out 

an apple a day keeps the doctor away 

and the other one spells out 

hello dave

## Verification of findings
with the rules implemented i got alerts from snort that showed bot activity 

<img width="943" height="260" alt="03-Alert-output" src="https://github.com/user-attachments/assets/a898cb42-439c-4031-90eb-d00cd31de890" />

<img width="1004" height="180" alt="04-Alert-output" src="https://github.com/user-attachments/assets/6c7171ed-5f27-44dc-bd8c-463945a07b7f" />

the morse code i discovered spells out 

an apple a day keeps the doctor away 

and the other one spells out 

hello dave


## Potential of compromise 
ash showmen in all the above sections the evidence of compromise is showen in the screanshots 

# Intrusion detection system

## IDS deployment 

snort instalation and configuration for ubuntu and windows 7 

<img width="467" height="98" alt="01-Snort-config-validation" src="https://github.com/user-attachments/assets/5021f93c-bf52-45ef-abd9-351ba6a8af99" />

<img width="751" height="504" alt="Screenshot 2026-12-14 221348" src="https://github.com/user-attachments/assets/399a028e-ec8b-4fa5-881d-3ac0a93fa603" />


## Detection rules development

the 3 rules developed for the coursework 

<img width="870" height="155" alt="02-Local-rules" src="https://github.com/user-attachments/assets/8357b111-dad1-4c49-968e-1da6083a62cc" />

## IDS testing 

this is the testing of the rules and the evedence.
<img width="965" height="108" alt="image" src="https://github.com/user-attachments/assets/72870d04-fe1a-4586-bfbb-693b02a281db" />

<img width="987" height="54" alt="image" src="https://github.com/user-attachments/assets/9f620a75-ff61-4256-8899-b7bc984c271d" />




## False positives
as showmen in the evidence the rules work but as i had to work around the sum check there are a lot of alerts 

## Evaluation of limitations 
the evidence for this section is reflected by all evidence added to the previous sections of this GitHub 






# snort install 

i have then installed snort on both the windows 7 and ubuntu machines with the images of the downloads showen below 

windows 7

<img width="714" height="444" alt="Screenshot 2026-12-14 192332" src="https://github.com/user-attachments/assets/5c2ea5c8-b40d-4e6e-9db3-631d17e3e9fc" />

ubuntu 

<img width="861" height="492" alt="Screenshot 2026-12-14 203428" src="https://github.com/user-attachments/assets/80cf4022-70bd-42bf-8247-ea6aeda9727c" />

# bot and controler install 

now i will be installing the bot and controller but while i have been trying install the bot and controller i ran into some problems with the windows 7 machine and it wouldnt let me run the bot on that device but i can run both on ubuntu as shown below

<img width="591" height="760" alt="image" src="https://github.com/user-attachments/assets/54fe70fe-64ea-457f-83a0-8ac0682cb12b" />

# running the bot and controller on the ubuntu machine

i will be using both bot and controller on the ubuntu machine as i haven't been able to get it working on the windows 7 machine 

# wireshark

using Wireshark while the bot and controller where connected i found these when following the TCP stream of the packets

<img width="689" height="216" alt="image" src="https://github.com/user-attachments/assets/310c4d7f-cebf-49da-90e3-211a5f7f94c7" />

<img width="683" height="197" alt="image" src="https://github.com/user-attachments/assets/a1f99788-8e6a-4198-b116-3e229cde9715" />

i got this from bills sample file in the course work github section

<img width="638" height="215" alt="image" src="https://github.com/user-attachments/assets/f6a7eac9-b743-40ab-bb05-ec649351aa65" />

i got this morse code alphabet from google to translate these morse code ciphers from the findings into readable text

<img width="442" height="415" alt="image" src="https://github.com/user-attachments/assets/d65d8266-9420-4d70-a9fa-538ffe5f64fe" />

<img width="638" height="215" alt="Screenshot 2026-12-16 194037" src="https://github.com/user-attachments/assets/09c18870-1b54-47a8-80fa-d7161e4fdf13" />


the encryption from this morse code comes out as hello Dave

<img width="723" height="421" alt="image" src="https://github.com/user-attachments/assets/e08a84c5-0b4e-4374-b3e2-f59efd595d67" />

the encryption from here comes out as an apple a day keeps the doctor away
 



# snort

## I have added 3 rules 

the  1st checks the port and detects the usage of port 5000 to 5010

the 2nd rule checks for specific plaintext found by the wire shark scan the scan checks for the phrase "the citys of france"

the 3rd rule checks for the phrase "bye"and aleart i the phrase is detected 

i have set these rules to be in only ports 5000 to 5010 to reduce the chances of false positives 

<img width="1401" height="580" alt="image" src="https://github.com/user-attachments/assets/d90ba846-3d67-444e-91bc-157c1db50ef4" />

i configured the rules and have tested to verify that they configure successfuly as showen in the screanshot below

<img width="467" height="98" alt="image" src="https://github.com/user-attachments/assets/78b37f76-4c4f-4cc9-b4c7-a7e845d152f7" />

i have added the ports to the config file

<img width="505" height="89" alt="image" src="https://github.com/user-attachments/assets/c6555fcb-8de4-4ff6-8ca8-cead412b9abc" />

i have created a log file and exported a snort log into it and after viewing a the log i can see that my filters are there
the botnet payload contains the phrase the cities of france 

<img width="420" height="715" alt="image" src="https://github.com/user-attachments/assets/4dc8ab7e-2f67-438f-a965-5c98f667e1e1" />
the botnet bye content contains the word bye in it 

<img width="496" height="395" alt="image" src="https://github.com/user-attachments/assets/74a3bfaa-c3be-47ed-a6fe-2cb6a7a7a843" />

and the possible botnet is any packets suing 5000 to 5010

<img width="247" height="71" alt="image" src="https://github.com/user-attachments/assets/83a397fb-dd0e-435f-9f9d-8786fe7e79b7" />

i also have the alert file in the log showing all alerts

i have a similar screenshot that matches what was given 
this shows the payload alert

<img width="511" height="92" alt="image" src="https://github.com/user-attachments/assets/98acb8f2-9508-4a6a-925d-fff5581359ca" />


<img width="704" height="580" alt="image" src="https://github.com/user-attachments/assets/44805a18-8fec-4179-9662-a665ab7065a1" />

~bot on windows 7 and the controller on ubuntu 

i have got the bot set up on ubuntu now and i will be runing the same tests as i did when i was on the ubuntu server 

the bot now runs on the windows 7 server

<img width="704" height="360" alt="image" src="https://github.com/user-attachments/assets/ede718ff-e939-49bb-866c-d79359611865" />

i used the wire hark on the windows device while the bot was active and this is the results 

<img width="532" height="410" alt="image" src="https://github.com/user-attachments/assets/8e7c41fb-a27f-4935-b4b7-0225d0e101d9" />

this is the code from the bot and controller from the Ubuntu side

i have taken the large output and used cyber chef to sho me that it is a gif file 

<img width="981" height="700" alt="image" src="https://github.com/user-attachments/assets/85b8f698-e822-4fd5-ac8e-e563c8836d87" />
