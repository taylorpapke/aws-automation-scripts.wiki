### Setting up Automation: 
[https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html)

To set up Automation, a capability of AWS Systems Manager, you must verify user access to the Automation service and situationally configure roles so that the service can perform actions on your resources. We also recommend that you opt in to the adaptive concurrency mode in your Automation preferences. Adaptive concurrency automatically scales your automation quota to meet your needs. For more information, see [Allowing Automation to adapt to your concurrency needs](https://docs.aws.amazon.com/systems-manager/latest/userguide/adaptive-concurrency.html)...

## Verifying user access for runbooks
Verify that you have permission to use runbooks. If your user, group, or role is assigned administrator permissions, then you have access to Systems Manager Automation. If you don't have administrator permissions, then an administrator must give you permission by assigning the AmazonSSMFullAccess managed policy, or a policy that provides comparable permissions, to your user, group, or role.

## Configuring a service role (assume role) access for automations
Automations can be initiated under the context of a service role (or assume role). This allows the service to perform actions on your behalf. If you don't specify an assume role, Automation uses the context of the user who invoked the automation...

## Method 1: Use AWS CloudFormation to configure a service role for Automation: 
[https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup-cloudformation.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup-cloudformation.html)

You can create a service role for Automation, a capability of AWS Systems Manager, from an AWS CloudFormation template. After you create the service role, you can specify the service role in runbooks using the parameter AutomationAssumeRole...

## Method 2: Use IAM to configure roles for Automation: 
[https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup-iam.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup-iam.html)

If you need to create a service role for Automation, a capability of AWS Systems Manager, complete the following tasks. For more information about when a service role is required for Automation, see [Setting up Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html)...

## Allowing Automation to adapt to your concurrency needs: 
[https://docs.aws.amazon.com/systems-manager/latest/userguide/adaptive-concurrency.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/adaptive-concurrency.html)

By default, Automation allows you to run up to 100 concurrent automations at a time. Automation also provides an optional setting that you can use to adjust your concurrency automation quota automatically. With this setting, your concurrency automation quota can accommodate up to 500 concurrent automations, depending on available resources...

## Implement change controls for Automation: 
[https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-change-calendar-integration.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-change-calendar-integration.html)

By default, Automation allows you to use runbooks without date and time constraints. By integrating Automation with Change Calendar, you can implement change controls to all automations in your AWS account. With this setting, AWS Identity and Access Management (IAM) principals in your account can only run automations during the time periods allowed by your change calendar. To learn more about working with Change Calendar, see [Working with Change Calendar](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-change-calendar-working.html)...