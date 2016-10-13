Link to HMT's help page:
http://homermultitext.github.io/hmt-docs/vm/install/

Janey's notes from Summer 2015 (so some folder names have changed):    
turn off: vagrant halt   
pull from common source: git pull   
Synch: refresh-hmt.sh  
One time set up: git clone   
where am I?: pwd   
Forget what you’ve been editing: git status (see what need to add & commit)   


To open  
cd Desktop  
cd vm2015/   
vagrant up   
or
cd editors-vm/
vagrant up

Accessories   
LXTerminal  

Clone?   
HTTPS in github   
Terminal:  
	cd /vagrant/  
	git clone [paste]  

	cd 2015office3/  
	git pull  

Validate  
	(copy file into shared scripts)  
	cd Desktop  
	just type in name of file under LXTerminal  
	go into build to report to webpage  
	
	Make sure correct  
		don’t worry about presentational forms   
	Run validation every time take a break   
	->Have to go to scripts folder within furman before running   

	./validate.sh urn:cite:hmt:msA.251v   



XML   
	Programming -> XML editor   
	(or on mac under Oxygen or atom)   

Commit changes  
	git pull   
	git commit -m “___your message here___” -a   
		-a (all)   

GIT   
1. distributed   
2. shared   
3. full history of every commit   

	
Whole daily cycle example   
	refresh-hmt.sh   
	git pull (in vm cd Desktop/2015office3 and/or /vagrant/)   
	do work   
	git add MyIliad.xml   
	git commit -m “Edited 5 more lines! Hooray”    
	git push    

Make Comment (so XML will ignore what is between)   
 <!- -   
- ->   
	