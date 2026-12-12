# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT
<img width="736" height="167" alt="680008069-b840098b-4676-4960-a27e-dbdbdb20ce64" src="https://github.com/user-attachments/assets/c89ef4b6-b5fa-4118-bb73-b33d77dcb4e3" />



cat < file2
## OUTPUT

<img width="667" height="167" alt="683694539-940187bf-fe32-43a7-bf37-3e08558f0f5d" src="https://github.com/user-attachments/assets/78ad646a-c7ff-44ee-8458-e01b8d278969" />

# Comparing Files
cmp file1 file2
## OUTPUT
 <img width="587" height="68" alt="683694601-186b3a71-dde8-45a8-b989-bca003bc322f" src="https://github.com/user-attachments/assets/ec9782dc-e553-4e8a-b6ae-9df5e67fb264" />

comm file1 file2
 ## OUTPUT
<img width="557" height="302" alt="683694685-f3d5ee8b-b433-4f45-976e-570360072e9b" src="https://github.com/user-attachments/assets/c74cf963-1a40-4e0f-8585-e8be8267232a" />

 
diff file1 file2
## OUTPUT
<img width="637" height="343" alt="683694728-3c90ec31-84c0-49f6-845c-cd896713346b" src="https://github.com/user-attachments/assets/5ad79da0-adf0-422f-b312-c4c43da5c324" />


#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT
cut -d "|" -f 1 file22
## OUTPUT
<img width="642" height="136" alt="683695364-c8fcd2ad-bb1e-4579-aa9b-b04e0ad71176" src="https://github.com/user-attachments/assets/f3d040cf-ce07-4614-b99a-b6a6f5fd5974" />




cut -d "|" -f 2 file22
## OUTPUT
<img width="603" height="137" alt="683695412-667613f4-7712-4b3e-8b3d-a4e8c9f2a9f4" src="https://github.com/user-attachments/assets/4eaa3d25-c97e-4b3a-8888-17ad3673b379" />


cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT
<img width="602" height="102" alt="683695490-155600e4-9218-4b49-af80-1fb502588fee" src="https://github.com/user-attachments/assets/4fc1b375-f53d-4196-bd3d-36ebc6ec29b2" />



grep hello newfile 
## OUTPUT
<img width="557" height="75" alt="683695559-5a8635b3-636e-4345-a077-fca21e6a4ca2" src="https://github.com/user-attachments/assets/7e5a5fa7-db34-4b0d-bbd7-724508d255b5" />




grep -v hello newfile 
## OUTPUT
<img width="558" height="70" alt="683695656-18df7c8e-469e-449d-9096-9423753c10cd" src="https://github.com/user-attachments/assets/3828e40b-56bf-4c7f-b020-6d698b146a7d" />



cat newfile | grep -i "hello"
## OUTPUT

<img width="712" height="103" alt="683695780-49280236-4cd0-431d-9330-8529c2bd609e" src="https://github.com/user-attachments/assets/a94a51c6-301a-41b2-93c8-e2985d2cc601" />



cat newfile | grep -i -c "hello"
## OUTPUT
<img width="736" height="75" alt="683695883-2a60d362-373f-461e-b86d-797676787ad3" src="https://github.com/user-attachments/assets/522ad0ca-54b2-410d-9af4-49611464ac4f" />




grep -R ubuntu /etc
## OUTPUT

<img width="548" height="92" alt="683695956-544e7bf2-1255-43b1-8184-055c1d6e0eb7" src="https://github.com/user-attachments/assets/9283f4fe-7e2b-4010-bbbf-5724d8f36a39" />


grep -w -n world newfile   
## OUTPUT


cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT

<img width="612" height="92" alt="683696030-66b1c92e-21f4-413f-a015-6ce2d111b4ac" src="https://github.com/user-attachments/assets/1c502a23-7fd5-4381-9b31-d858f76dd4f2" />


egrep -w '(H|h)ello' newfile 
## OUTPUT

<img width="600" height="91" alt="683696072-0fb64780-b4e8-40cb-bc12-8b6064ef7019" src="https://github.com/user-attachments/assets/085a2b06-014a-45b6-9fe9-8483601f287d" />


egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT

<img width="642" height="92" alt="683696109-0d391ada-52e0-4aa3-9d49-f220620c385e" src="https://github.com/user-attachments/assets/519b11e8-5e3c-465a-a76d-a9590eccf458" />



egrep '(^hello)' newfile 
## OUTPUT

<img width="521" height="65" alt="683696139-6703c899-2829-4112-9fe9-8f941324f9d7" src="https://github.com/user-attachments/assets/84a0f39e-90b8-4c9a-aaec-1cee7454ee4c" />


egrep '(world$)' newfile 
## OUTPUT

<img width="542" height="125" alt="683696206-d46edaf8-cf91-4221-a8f8-afa789155fff" src="https://github.com/user-attachments/assets/28687526-ede8-4232-84f6-3345fff05e67" />


egrep '(World$)' newfile 
## OUTPUT


egrep '((W|w)orld$)' newfile 
## OUTPUT

<img width="616" height="122" alt="683696272-863f140f-ed4a-42df-a51e-3702ab08a856" src="https://github.com/user-attachments/assets/263e0bf8-b74a-4cf1-9a11-7fc7b7a15c38" />


egrep '[1-9]' newfile 
## OUTPUT

<img width="501" height="58" alt="683696683-a1dec001-baff-4006-bc95-49e7cade7111" src="https://github.com/user-attachments/assets/b451d491-f594-4486-b58a-f860f59bc59e" />


egrep 'Linux.*world' newfile 
## OUTPUT
<img width="587" height="90" alt="683696578-3cf7092a-6d5c-4257-8f1b-8a10fe3b47f0" src="https://github.com/user-attachments/assets/abc865ba-345a-4ba1-a7c3-3d86d95f6c42" />


egrep 'Linux.*World' newfile 
## OUTPUT


egrep l{2} newfile
## OUTPUT



egrep 's{1,2}' newfile
## OUTPUT 
<img width="561" height="120" alt="683696831-fa207670-594a-469e-ba3c-1c3cdd0ba9ad" src="https://github.com/user-attachments/assets/cd4b2c5c-f7ee-4694-a6e0-26a309da906c" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT


<img width="490" height="67" alt="683696915-367fa620-5b80-4442-bfc9-4969e1cd7288" src="https://github.com/user-attachments/assets/61322b94-28f8-49c6-9a89-fa7e0603adb9" />

sed -n -e '$p' file23
## OUTPUT

<img width="503" height="55" alt="683696991-0de22c09-82b4-4773-b33e-f3acf797664e" src="https://github.com/user-attachments/assets/46dc28a1-8215-435e-adca-fca7ab70ae07" />


sed  -e 's/Ram/Sita/' file23
## OUTPUT
<img width="576" height="271" alt="683697053-6dcbe5d9-4372-409d-a931-6ee5d19cd1c9" src="https://github.com/user-attachments/assets/1d2db200-ea19-46da-974c-b39af5b4f317" />



sed  -e '2s/Ram/Sita/' file23
## OUTPUT

<img width="611" height="273" alt="683697116-97468a05-cf63-4ea0-ab83-f13838234a4b" src="https://github.com/user-attachments/assets/8397b85b-03fd-4877-b6bb-eda49293a621" />


sed  '/tom/s/5000/6000/' file23
## OUTPUT

<img width="611" height="263" alt="683697294-bdc274b6-3b6c-44e5-89a3-bb70e57ae397" src="https://github.com/user-attachments/assets/fd6962cb-eba8-4323-864e-05dd2a47f67b" />


sed -n -e '1,5p' file23
## OUTPUT


<img width="606" height="182" alt="683697356-943a2059-b374-477a-9277-aa902f2580d7" src="https://github.com/user-attachments/assets/89ab829f-1943-40b2-bb61-ca7d346bbe60" />

sed -n -e '2,/Joe/p' file23
## OUTPUT


<img width="570" height="122" alt="683697504-2521e561-995a-4031-b0ad-74950cf3c7a9" src="https://github.com/user-attachments/assets/44ee76f4-5ce7-49fe-9148-092267e4c3bd" />


sed -n -e '/tom/,/Joe/p' file23
## OUTPUT

<img width="660" height="92" alt="683697586-beeab958-f15f-43dc-8432-f54ba0384112" src="https://github.com/user-attachments/assets/ff909734-5af2-4b7d-883f-cb2b40fe48ed" />


seq 10 
## OUTPUT

<img width="441" height="332" alt="683697631-fe8b536e-df93-43d3-ad1c-ad69a6a971b3" src="https://github.com/user-attachments/assets/ae27abe8-8c11-4011-92c9-95f160b27e08" />


seq 10 | sed -n '4,6p'
## OUTPUT


<img width="540" height="120" alt="683697677-9dab5244-03dc-4a62-bb5c-8b723f5bf9c9" src="https://github.com/user-attachments/assets/9908f59e-303c-4eca-a1e3-a705df86d81c" />

seq 10 | sed -n '2,~4p'
## OUTPUT



seq 3 | sed '2a hello'
## OUTPUT
<img width="500" height="152" alt="683697758-cb76a846-24a4-47f0-a4af-8236aa7137ab" src="https://github.com/user-attachments/assets/cc103c7f-92db-438e-bf93-aa3ec05048c6" />



seq 2 | sed '2i hello'
## OUTPUT

<img width="511" height="127" alt="683697899-d5f3093e-2187-4f07-95c9-86d3a20c2131" src="https://github.com/user-attachments/assets/444487b2-e70d-4033-8842-9e3d32152695" />

seq 10 | sed '2,9c hello'
## OUTPUT
<img width="545" height="122" alt="683698095-f522736b-611c-4991-a624-45b14fb678d4" src="https://github.com/user-attachments/assets/785b497a-2250-4a25-b0cb-b59c24001c21" />


sed -n '2,4{s/^/$/;p}' file23
## OUTPUT
<img width="665" height="123" alt="683698194-225a6285-7f1b-49b6-955b-dafd52420aed" src="https://github.com/user-attachments/assets/6297289e-1c39-4433-be47-8b897271128a" />

<img width="618" height="126" alt="683698243-e60353b0-d171-4b0b-a98a-7f17c79fcd01" src="https://github.com/user-attachments/assets/9c42aca4-b515-4c19-b505-f28daf946c82" />


sed -n '2,4{s/$/*/;p}' file23


#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT
<img width="535" height="187" alt="683698325-2b422bd2-3d8f-4ed5-9b0d-cd389e41f58b" src="https://github.com/user-attachments/assets/ecad6efc-a444-4f1b-84ce-e75c0a9239dc" />


cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="527" height="182" alt="683698395-d34fa903-2ebe-4d45-83ba-5df68012f72e" src="https://github.com/user-attachments/assets/b246bc42-70de-40f7-a4f2-055c382493e4" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
<img width="623" height="225" alt="683698491-a076874c-f96c-49fe-a5e8-e70c7e9cf2ec" src="https://github.com/user-attachments/assets/0f24c5e6-117c-4a44-98ed-6cedf03a13c3" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="537" height="102" alt="683698597-05a6cdb2-582b-4bf5-a762-457d6e22d1a6" src="https://github.com/user-attachments/assets/6cd4c119-70f3-45fe-a615-9321e02bffaa" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT

<img width="696" height="102" alt="683698645-32fd41b7-6e88-43e5-a822-de5f934ab6dd" src="https://github.com/user-attachments/assets/b75be216-86fb-4bec-9201-bff2fc4cde16" />


#Backup commands
tar -cvf backup.tar *
## OUTPUT
<img width="575" height="322" alt="683698707-21f148c9-b9fe-46b3-ba68-bdd98a318042" src="https://github.com/user-attachments/assets/a3d0f6ca-fe8a-40ba-b6c0-e05c54d5270b" />


mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT
<img width="792" height="393" alt="683698757-4f7046a0-c5af-4b02-b426-89102b5f2f93" src="https://github.com/user-attachments/assets/aa3740cf-ab31-4260-89a0-6ee77b631686" />


tar -xvf backup.tar
## OUTPUT
<img width="592" height="322" alt="683698812-df0c94f0-92a6-4a3d-bdff-252fcef046b2" src="https://github.com/user-attachments/assets/b481939a-7f68-4e4b-a006-edb036c150e3" />

gzip backup.tar

ls .gz
## OUTPUT
 
gunzip backup.tar.gz
## OUTPUT

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 <img width="798" height="120" alt="683698919-1b357eb6-cf7e-4843-b61f-75913759063b" src="https://github.com/user-attachments/assets/ea20e029-4a65-4134-aa7f-e672f75d7ce2" />

cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT
<img width="502" height="97" alt="683699058-4e4ac7c0-94be-4efc-919d-d5ef1b883b82" src="https://github.com/user-attachments/assets/9c7293e5-1ddc-494a-be87-af41fb32800a" />


cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT
<img width="901" height="710" alt="683699186-c1dac092-48e0-437d-8b4f-048cb1989038" src="https://github.com/user-attachments/assets/566fcd82-5dc3-4c66-8627-3dcfc63c1b2e" />

 
ls file1
## OUTPUT
<img width="480" height="77" alt="683699284-537977bf-57f6-4901-88f7-62642c359314" src="https://github.com/user-attachments/assets/dc070ac0-a263-44f1-b055-ac12045599de" />

echo $?
## OUTPUT 
./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 
 <img width="613" height="247" alt="683699343-91c252ec-9ca8-4a41-8f90-c95de85d6bbe" src="https://github.com/user-attachments/assets/5513ec38-01c3-41b7-a93d-a850fe2f6173" />

abcd
 
echo $?
 ## OUTPUT
<img width="483" height="122" alt="683699377-c7081577-3b38-4177-a5f9-ccedd16019d6" src="https://github.com/user-attachments/assets/f36aaecb-ed70-4851-aa19-5e7566f06ac0" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT
<img width="570" height="250" alt="683699482-9f17827f-dd6c-4109-8627-81c184bec07e" src="https://github.com/user-attachments/assets/47438eaf-bc10-4525-85ad-ad1e468ebb30" />



chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT
<img width="697" height="128" alt="683699517-3ca65461-aa29-42cd-80e1-501864fe0688" src="https://github.com/user-attachments/assets/c4b46cec-16c3-4178-be5e-53b41946b1cb" />


# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT
<img width="700" height="25" alt="683699612-ea2fe61a-4395-4399-b57f-afda8d8522db" src="https://github.com/user-attachments/assets/59e0e859-04e0-4060-a106-268e2c8330fd" />

# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT



# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT

# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT

# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
 
cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 
 
cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
 
 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT

<img width="940" height="174" alt="683699959-6f8e2fc3-5e7b-441c-ae7d-c041755e81a2" src="https://github.com/user-attachments/assets/09a76186-1a9c-4e02-ad5a-3f290f63d3a9" />

cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT
<img width="940" height="174" alt="683700013-ecaa318e-a14b-45b0-a4a1-d54ba9be13a7" src="https://github.com/user-attachments/assets/1dbf4ad3-76d7-49be-b28b-8a91a32bda98" />

cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT

 <img width="940" height="174" alt="683700118-1079951b-2546-49ca-a186-3bc9b01fe7f1" src="https://github.com/user-attachments/assets/5c223498-4a7c-4001-9898-542827b9092d" />

cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT
<img width="940" height="192" alt="683700195-50fb9755-47e8-40c9-82f1-b3d8cc798b40" src="https://github.com/user-attachments/assets/d0f418d9-3492-42b7-af85-bbf454387ed0" />

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 
cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT
<img width="940" height="118" alt="683700336-626b9637-b01f-49fa-9503-3a96a4178ab3" src="https://github.com/user-attachments/assets/92223ef7-d8b1-484a-b5a7-897b72879224" />


 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT



$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 

 <img width="966" height="214" alt="683700435-14d46153-45a6-404a-9ddf-f1355058c2af" src="https://github.com/user-attachments/assets/085e2c6b-2f0f-4bb4-aed9-62dd41ad90a2" />

 ./funcex.sh 1 2

 
cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3
 
 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3
 <img width="940" height="48" alt="683700528-07bc3ae5-5102-4e81-b3db-248baa731246" src="https://github.com/user-attachments/assets/539636c5-3189-41da-9f82-15176bbe3af2" />

cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3
 <img width="940" height="148" alt="683700615-a43e7752-8539-4ad7-8ed4-c20edf5700f1" src="https://github.com/user-attachments/assets/b3494119-06a7-4428-b043-e4557e86e60a" />

 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 
 <img width="940" height="148" alt="683700697-8549ca61-3ecd-48fd-b5d5-2ad8bae22d39" src="https://github.com/user-attachments/assets/059be74d-3c77-4d40-a6e1-8d6523d75762" />

cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 

<img width="940" height="343" alt="683700831-efc6f6b7-7ab3-4383-b81b-0f58222e7feb" src="https://github.com/user-attachments/assets/4bb044db-35dc-44b8-bec0-84b7ffae1eaf" />

# RESULT:
The Commands are executed successfully.
