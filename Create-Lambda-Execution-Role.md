Lambda Execution Role Predefined Creation

Creating an execution role in the IAM console
By default, Lambda creates an execution role with minimal permissions when you create a function in the Lambda console. You can also create an execution role in the IAM console.

* To create an execution role in the IAM console

* Open the Roles page in the IAM console.

* Choose Create role.

* Under Common use cases, choose Lambda.

* Choose Next: Permissions.

* Under Attach permissions policies, choose the AWS managed policies AWSLambdaBasicExecutionRole and AWSXRayDaemonWriteAccess.

* Choose Next: Tags.

* Choose Next: Review.

* For Role name, enter lambda-role.

* Choose Create role.