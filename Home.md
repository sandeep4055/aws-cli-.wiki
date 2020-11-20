#Welcome to the aws-cli- wiki!

import os
import subprocess
os.system("aws configure")
os.system("clear")

os.system(" tput  setaf 1 ")
print(" \t\t\t\t\t\t\t\t\t!!....Welcome to AWS Automation World....!! ")
os.system(" tput setaf 7 ")
print(" \t\t\t\t\t\t\t\t\t---------------------------------------------- ")

os.system(" tput setaf 3 ")
print("""
\t\t\t\t\t\t\t\t\tpress 1 : to launch the ec2 instance
\t\t\t\t\t\t\t\t\tpress 2 : to create ebs volume 
\t\t\t\t\t\t\t\t\tpress 3 : to create s3 bucket
\t\t\t\t\t\t\t\t\tpress 4 : to create a new key-pair
\t\t\t\t\t\t\t\t\tpress 5 : to see all of your aws key-pairs
\t\t\t\t\t\t\t\t\tpress 6 : to delete your aws key-pair
\t\t\t\t\t\t\t\t\tpress 7 : to create aws security-group
\t\t\t\t\t\t\t\t\tpress 8 : to see all of your aws security-groups
\t\t\t\t\t\t\t\t\tpress 9 : to delete your aws security-group
\t\t\t\t\t\t\t\t\tpress 10: to create cloud front distrubution for s3 bucket
\t\t\t\t\t\t\t\t\tpress 11: to list your cloud front distrubution
\t\t\t\t\t\t\t\t\tpress 12: to upload file in s3
\t\t\t\t\t\t\t\t\tpress 13: to see list of your s3 buckets
\t\t\t\t\t\t\t\t\tpress 14: to create snapshot of the volume
\t\t\t\t\t\t\t\t\tpress 15: to see all our ebs volumes
\t\t\t\t\t\t\t\t\tpress 16: to attach ebs volume to ec2-instance
\t\t\t\t\t\t\t\t\tpress 17: to detach ebs volume from ec2-instance
\t\t\t\t\t\t\t\t\tpress 18: to delete s3 bucket
\t\t\t\t\t\t\t\t\tpress 19: to see all your ec2 instance
\t\t\t\t\t\t\t\t\tpress 20: to stop ec2 instance
\t\t\t\t\t\t\t\t\tpress 21: to terminate ec2 instance
\t\t\t\t\t\t\t\t\tPress 22 :Exit the Program

      """)
while True:
 os.system(" tput setaf 2 ")
 USER = input(" enter ur choice : ")
 print("USER ",end="")
 os.system(" tput setaf 7 ")
 if int(USER)==1 :
  count=input(" enter how many instances you want to launch : ")
  key=input(" enter name of your key : ")
  subprocess.getoutput("aws ec2 run-instances --image-id  ami-0e306788ff2473ccb --instance-type t2.micro --count {} --subnet-id subnet-e11b1289 --security-group-id sg-0bde55dbfd3dea5f4 --key-name {} ".format(count,key))
  print("!! {} ec2-instances has been created !!".format(count))
 elif int(USER)==2:
  volsiz=input(" enter size of ebs volumeit is in GiB : ")
  subprocess.getoutput("aws ec2 create-volume --volume-type gp2 --size {} --availability-zone ap-south-1a".format(volsiz))
  print("your ebs volume of {}GiB size is created sucessfully".format(volsiz))
 elif int(USER)==3:
  id = input(" enter bucket name : ")
  os.system("aws s3 mb s3://{}".format(id))
 elif int(USER)==4:
  keyname=input(" enter your key name : ")
  os.system("aws ec2 create-key-pair --key-name {} --output text> {}.pem".format(keyname,keyname))
  print("your aws key-pair-{} is sucessfully created".format(keyname))
 elif int(USER)==5:
  os.system("aws ec2 describe-key-pairs")
 elif int(USER)==6:
  delkey=input(" enter key-name to delete : ")
  os.system("aws ec2 delete-key-pair --key-name {}".format(delkey))
  print("your {} keypair is deleted".format(delkey))
 elif int(USER)==7:
  secname=input(" enter security group name to create : ")
  subprocess.getoutput("aws ec2 create-security-group --group-name {} --description mysecuritygroup ".format(secname))
  print("your aws security-group {} is sucessfully created".format(secname))
 elif int(USER)==8:
  os.system("aws ec2 describe-security-groups")
 elif int(USER)==9:
  delname=input(" enter security group name to delete : ")
  subprocess.getoutput("aws ec2 delete-security-group --group-name {}".format(delname))
  print("your aws security-group {} is deleted".format(delname))
 elif int(USER)==10:
  cfname=input(" enter your s3 bucket name : ")
  subprocess.getoutput("aws cloudfront create-distribution  --origin-domain-name {}s3.amazonaws.com".format(cfname))
  print("your cloud front distrubution for s3 bucket named{} is sucessfully created".format(cfname))
 elif int(USER)==11:
  os.system(" aws cloudfront list-distributions")
 elif int(USER)==12:
  s3up=input(" enter your upload file name : ")
  s3bu=input(" enter your bucket name : ")
  os.system("aws s3 cp {} s3://{}/{}".format(s3up,s3bu,s3up))
 elif int(USER)==13:
  os.system("aws s3 ls")
 elif int(USER)==14:
  snid=input(" enter ur volume-id : ")
  os.system("aws ec2 create-snapshot --volume-id {} ".format(snid))
 elif int(USER)==15:
  os.system("aws ec2 describe-volumes")
 elif int(USER)==16:
  ebsvol=input(" enter volume id : ")
  ebins=input(" enter instance-id : ")
  subprocess.getoutput("aws ec2 attach-volume --volume-id {} --instance-id {} --device /dev/sdf ".format(ebsvol,ebins))
  print("!!your ebs volume of id {} is sucessfully attached to instance-id {} !!".format(ebsvol,ebins))
 elif int(USER)==17:
  ebsdch=input(" enter volume id : ")
  subprocess.getoutput("aws ec2 detach-volume --volume-id {}".format(ebsdch))
 elif int(USER)==18:
  delbuc=input( " enter your bucket name : ")
  os.system("aws s3 rb s3://{} --force  ".format(delbuc))
 elif int(USER)==19:
  os.system("aws ec2 describe-instances")
 elif int(USER)==20:
  inst=input(" enter ur instance-id to stop :")
  subprocess.getoutput("aws ec2 stop-instances --instance-ids {}".format(inst))
  print("!!your instance id-{} has been stopped!!".format(inst))
 elif int(USER)==21:
  terid=input(" enter ur instance id to terminate : ")
  subprocess.getoutput("aws ec2 terminate-instances --instance-ids {}".format(terid))
  print("!!your instance id-{} has been terminated!!".format(terid))
 elif int(USER)==22:
  break
 else:
  print(" !! Not SUPPORTED OR OUT OF RANGE !!")