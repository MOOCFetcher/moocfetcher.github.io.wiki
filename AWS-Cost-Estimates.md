Monthly estimate of AWS costs, broken down by service.

| Service         | Cost/Unit    | Units               | Total Cost   |
| -----------     | ------------ | -------             | ------------ |
| [S3]            | $0.0300/Gb   | 2000Gb <sup>1</sup> | $60          |
| [Data Transfer] | $0.090/Gb    | 1000Tb <sup>2</sup> | $90          |

[S3]:http://aws.amazon.com/s3/pricing/
[Data Transfer]:http://aws.amazon.com/s3/pricing/

#### Total: $150

<sup>1</sup>Assuming storage for 4Gb per course, for 500 courses.

<sup>2</sup>Assuming 250 courses on average are transferred to other storage providers every month.

### Service that still needed to be estimated

S3 and the data transfer costs associated with that will form the bulk of our costs.
But we use the following services as well, to a small extent.

* [RDS](https://aws.amazon.com/rds/pricing/)
* [ECS](https://aws.amazon.com/ec2/pricing/)
* [Lambda](https://aws.amazon.com/lambda/pricing)
* [AWS API Gateway](https://aws.amazon.com/api-gateway/pricing/)
* [Cloudfront](https://aws.amazon.com/lambda/pricing/)
* [SNS](https://aws.amazon.com/sns/pricing/)
* [Route53](https://aws.amazon.com/route53/pricing/) (if required)


