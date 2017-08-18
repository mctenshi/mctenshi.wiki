Works with cloudwatch
---------------------

In case of alarm of HTTP400 or HTTP500 that created in Elastic Beanstalk environment, if there is 1 alarm previous time and there is no alarm current time then alarm status changing to INSUFFICIENT. To avoid this, go CloudWatch Management Console and search for the alarm (ex: search with keyword HTTP400) then modify "Treat missing data as" option as "good". If alarm changed in Elastic Beanstalk environment again, this modification has reset.