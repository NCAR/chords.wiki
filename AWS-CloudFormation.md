## Hints
* The *template* is the primary CloudFormation artifact. It defines the system that will be provisioned. 
  It is JSON, with a mechanism for adding comments (funny, I came up a similar configuration
  scheme for *udp_forwarder*).
* There are several ways that you can initialize a template. You can start with an existing template, 
  and you can have the CloudFormer tool create a template from an existing AWS instance. I first tried 
  CloudFormer, but it was very complicated and wanted to create a a bunch of specifications that 
  didn't mean anything to me. Finally, I just started with a Rails sample template, and edited this. 
  It was quite straightforward.
* Disable 'Rollback' (in Advanced options) in order to preserve the instance if the provisioning fails. 
  Then you can log in and check the log files to find out what went wrong.
* It's easy to miss selection of the "KeyName" on the parameters page. You need to provide this if you want
  to be able to ssh into the running system.
* `tail -f /var/log/cfn-init.log` seems to be the best way to track the provisioning.
* You will see the CloudFormation stack instances listed on the CloudFormation service page, as well as 
  in the EC2 dashboard.
* If you stop or restart the instance, a new IP will be assigned to it.

## Creating a Stack
A stack is simply an EC2 instance of your template. You start the provisioning process from the CloudFormation
service, but after that you control the instance from the EC2 dashboard. Two exceptions are that you can
update, and/or delete the stack (instance) from the same CloudFormation service. (At the moment
I don't know what 'update' means).

* Choose the CloudFormation service from the AWS services menu on the web interface. 
* Punch "Create Stack" to start the process.
* Configure:
  1. In the "Select Template" tab, give the stack a name. Upload the template file from your local machine,
     or have it fectched from S3 at: https://s3-us-west-2.amazonaws.com/chords-template/chords.template.
  2. In the "Specify Parameters" tab, you can stick with the default values for now. But select an EC2 KeyPair
     which will allow you to ssh into the instance.
  3. In the "Options" tab, open the Advanced section, and change "Rollback on Failure" to *No*. This will
     keep the instance running when the provisioning fails, so that you can log in and diagnose the problem.
  4. In the "Review" tab, verify that everything looks good, and then mash the Create button. You will be taken
     to the stack summary page. Select the stack, and go to the Events tab to watch the progress of the stack
     creation.
  5. Once the stack is running, the Outputs tab will provide a URL for the new CHORDS portal.

## The Template
### Notes
* The most useful bit of information seems to be: http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-init.html.
* Being JSON, it's really easy to create a malformed template. There are tools, such as the AWS Eclipse add-on,
  which can verify well formed JSON.
* However, it seems that the only way to debug a template is to repeatedly create a new stack, ssh into
   the system, and examine the files in */var/log/*. (You did remember to select the AWS KeyPair, and 
   to disable rollback?).
* *Configsets* have a number of sections, which define different families of actions. The most important fact
  is the order in which these are executed, which the documentations tells us: 

> The cfn-init helper script processes these configuration sections in the following order: 
> packages, groups, users, sources, files, commands, and then services. If you require a different 
> order, separate your sections into different config keys, and then use a configset that specifies 
> the order in which the config keys should be processed.

### Structure
The [AWS CloudFormation Reference](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
is the ultimate source of information. However, it doesn't give a very good
"big picture" overview of how everything fits together. Here are some concepts that I've gleaned.

The [template anatomy](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
is a good place to start. 

The only required section is *Resources*, but our template contains the following
top-level sections:
* *Description*: A concise summary of what the stack provides.
* *Parameters*: User settable parameters that will appear during the CloudFormation stack creation process.
* *Mappings*: Simply a set of hashes that other parts of the template can reference.
* *Resources*: This is the main section, with multiple entries. Each resource defines an AWS resource
  that will be provisioned or referenced. Thus, you might have resources defined for an EC2 instance, an 
  ElasticIP value, an S3 bucket, etc. You can provision multiple EC2 Instances if that is your
  stack architecture design.
* *Outputs*: Defines results from the stack creation process that will appear in the Outputs tab
  of the CloudFormation console.

### The EC2 Instance Resource
The CHORDS template specifies one machine image resource, which is named *WebServer*. Within *WebServer* 
are the following sections:
* *Type*: Specifies an EC2 Instance.
* *Properties*: Information on how to build the EC2 instance. The name of a canned AWS AMI is determined,
  security groups are assigned, and so on. The *UserData* section specifies a script which will be
  run once when the instance is finally running. This script initiates installation of the application
  infrastructure.
* *MetaData*: This specifies a JSON structure that will be available to the *UserData* script, once the 
  EC2 instance is running. For CHORDS, the *UserData* calls *cfn-int*, which uses this information.
  *This is where the bulk of the application bootstrapping takes place.*
* *CreationPolicy*: Specifies a time limit allowed for stack creation.

## Eclipse
* You can easily survive without using Eclipse, just using the online AWS management tools.
* You can install the AWS Tools For Eclipse, which provides an Eclipse interface to AWS.
* However, access credentials  (Access Key ID and a Secret Key) are required for this remote access. These 
  are part of the AWS IAM system. You can go to that page, select the user, and see a list of Access Key ID. 
  The Secret Key is only available once, when you create an Access Key. Save both in a secure location.



