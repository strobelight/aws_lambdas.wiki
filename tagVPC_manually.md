
# Manual setup
Summary of steps (details to follow):
* create a lambda function from a zip of the python script
    * create a role to give permissions to create a log stream, push logs / events, update VPC tags
* create a rule to run the function when VPC tags change
* repeat for different regions
---
## create lambda function
In aws console, find Lambda service, and click **Create Function**
* **Author from scratch**
* Function name: tagVPC
* Runtime: python2.7
* Permissions (expand dropdown)
    * choose existing role if another lambda function role exists with permissions to log and access EC2 (AutotaggerLambdaExecutionRole works provided autotagger lambda deployed)
    * otherwise, create your own:
        * **Create a new role with basic Lambda permissions**
        * we'll modify it next
* Click **Create function**
---
## Customize Execution Role if not using pre-existing one
If following these steps in order, you should be in the Lambda -> Functions -> tagVPC already; if not, use aws console to get there.

Scroll down until you find **Execution role**. If not using a pre-existing one, it'll create a role, **tagVPC-role-**_randomchars_. There should be link just below it to view it, click the link for editing.

Use the dropdown arrow to expand the policy.  

Click **Edit policy** and see warnings, click **Expand all**, and go to each **Resources** dropdown, and change from **Specific** to **All resources** bubble.

After changing all Resources to use All resources, click **Review policy**, review, and if happy, click **Save changes**.

Also, an EC2 policy needs to be added to this _tagVPC-role_, so click **Attach policies**, in search box enter **EC2F** and check the box next to **AmazonEC2FullAccess**, and click **Attach policy**. 

Now when refreshing the page for _tagVPC_, you'll see the additional roles at the top.

---
## Adjust Basic Settings
While still in Lambda -> Functions -> tagVPC, scroll down to **Basic Settings**.

* Description: Tag VPC per company policy
* Memory: 128MB
* Timeout: 5min
* Click Save

---

Should now have something like this. Next code upload.

TBD

---
## Create zip of source file and upload
In this case, nothing special about the python script, it uses standard modules available to lambda functions so nothing else to include in the zip file.

* Clone this repository
* Create a zip file containing just the python code, `update_vpc_tags.py`, that the browser has access to by copying the file to your browsers' downloads directory and zip it there. The zip file should not contain any paths, relative or absolute, only the python file itself.
* In **Function code** block, choose **Upload a .zip file** in the _Code entry type_ dropdown, click **Upload** and traverse to the zip file created in the downloads directory
* In the **Handler** block, replace `lambda_function` with filename excluding the extension, in this case `update_vpc_tags` so that all together the box has `update_vpc_tags.lambda_handler`.
* Click Save to have file uploaded

---
## Create Environment variables
Scroll down to the **Environment variables** section of the lambda function. Enter the following key/value pairs:

    DataClassification   Company Confidential
    CustomerName         Customer Generic
    ProductFamily        Product Family
    ResourceOwner        resource-owner@company.com

### _Note the last one you need to change on your own._

The screen should look similar to this:

TBD

Click Save when done.

If some debugging is necessary, another environment variable, `LOGLEVEL` may be set to `DEBUG`. When done debugging, set back to the default, `ERROR` or simply remove it. 

A `LOGLEVEL` set to `INFO` lets you see what tag key/values were written.

---
## Trigger on an Event
We want the python code to run when something special happens, and this can be done via a CloudWatch Event.

Scroll near top of lambda function and find the CloudWatch Events trigger, click it, and it will be added as a trigger condition.

TBD

Scroll down and find the **Configure triggers** section. 

In the dropdown, choose **Create a new rule**. Here's some settings:
* Rule name: VPCtagChange
* Rule description: trigger when VPC tags change
* Rule type: Event pattern
    * 1st dropdown: Auto Scaling
    * 2nd dropdown: AWS API call via CloudTrail

* Uncheck Enable Trigger
* Click Add
* Click Save

Click the new rule, **VPCtagChange** and in **Actions** dropdown, choose Edit.

Scroll down to **Event Pattern Preview** and click Edit.

Replace contents with the following, then click Save:
```
{
  "detail-type": [
    "Tag Change on Resource"
  ],
  "source": [
    "aws.tag"
  ],
  "detail": {
    "resource-type": [
      "vpc"
    ]
  }
}
```

Click **Add target** and our function name, **tagVPC** from Function dropdown. Ensure 1st dropdown for Lambda function, Configure version/alias set to default, Configure input set to Matched event.

Click **Configure details**

Click **Update rule**

---
## Test it

Now select a VPC in the same region as the lambda function you just uploaded and enabled, click the Tags tab, then click **Add/Edit Tags**, and change VPCname or add it, and click Save.

When you refresh, you should see VPCname set to the same value as Name, and the company policy additional tags as well. _Note that it will take a few seconds, to see the change. If after 30s, you still don't see the change, then something went wrong_.

The function also tags on new VPC's and ensures the Name has no spaces.

It is possible to test prior to uploading via your computer. Ensure you have python 2.7, boto3, and aws cli. If you can run `aws configure list` and see credentials and a region you should be good to go. Update the python file with a valid VPC in the `mySampleEvent` function, you may also have to correct the region information to match. Look over other values in the `tags` dict for what you'd like changed.

---
## Logs
The logs may be found in CloudWatch -> Logs -> /aws/lambda/tagVPC.  Once there, choose the top one since that's the most recent. Click the **Text** bubble, for easy scrolling.