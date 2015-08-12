* Choose the *CloudFormation* service from the AWS [services page](https://aws.amazon.com/).
* Mash *Create Stack* to start the CloudFormation wizard.
* Configure:
  1. In the "Select Template" page, give the stack a name. Paste the following link into 
     "Specify an S3 template URL": 
    * https://s3-us-west-2.amazonaws.com/chords-template/chords.template
  2. In the "Specify Parameters" page, you can stick with the default values for now. But select an EC2 KeyPair. 
     This will allow you to ssh into the instance.
  3. In the "Review" page, verify that everything looks good, and then mash the *Create* button. You will be taken
     to the stack summary page. Select the stack, and go to the *Events* tab to watch the progress of the stack
     creation.
  5. Once the stack is running, the *Outputs* tab will provide a URL for the new CHORDS portal.

If the provisioning fails, the instance will be stopped, and you won't know why. You can redo the process, 
and disable the rollback, so that the instance is left running. To do this, when on the *Options* page, 
open the Advanced section, and change "Rollback on Failure" to *No*. This will
keep the instance running when the provisioning fails, so that you can ssh in and diagnose the problem.

