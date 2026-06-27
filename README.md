# AWS Cloud Resilience - Stress Testing and Load Testing on AWS

A comprehensive guide and implementation of stress testing AWS cloud infrastructure using AWS FIS, Locust, and JMeter to ensure high availability and resilience under peak demand.

## Project Overview

This project demonstrates how to conduct effective stress testing on AWS cloud infrastructure to simulate extreme workloads and validate that applications remain highly available, scalable, and resilient under peak traffic conditions. It covers load testing EC2, Lambda, and RDS using industry-standard tools integrated with AWS services.

Project Link: https://www.linkedin.com/posts/vinita-baswant_aws-cloudcomputing-performancetesting-activity-7311228054578618371-6Gxx?utm_source=share&utm_medium=member_desktop&rcm=ACoAABpjHZ8B7Eh242YS93_LEpx-FHEw0zNv9ns

## Problem Statement

Many cloud applications fail unexpectedly during traffic surges because they were never properly stress tested. This project solves that by implementing a structured stress testing approach that identifies bottlenecks, optimizes resource usage, and ensures the infrastructure can handle peak demand without downtime.

## Key Features

AWS FIS Integration - Fault injection simulation for resilience testing
Locust Load Testing - Python-based distributed load testing tool
JMeter Performance Testing - Industry-standard load testing framework
Auto Scaling Validation - Verifies ASG scales correctly under load
Bottleneck Identification - Pinpoints performance issues before production
CloudWatch Monitoring - Real-time metrics during stress tests

## Technologies Used

AWS FIS - Fault Injection Simulator for chaos engineering
AWS EC2 - Target instances for load testing
AWS Lambda - Serverless function stress testing
AWS RDS - Database performance testing under load
AWS Auto Scaling - Validates elastic scaling behavior
AWS CloudWatch - Monitors metrics during stress tests
AWS Elastic Load Balancer - Traffic distribution during tests
Locust - Open-source distributed load testing tool
JMeter - Apache performance testing framework

## Architecture Diagram

Load Testing Tools (Locust / JMeter)
     |
     |
AWS Elastic Load Balancer
     |
     |-- EC2 Instance 1 (under stress)
     |-- EC2 Instance 2 (under stress)
     |-- EC2 Instance N (auto scaled)
          |
          |
     AWS RDS (database load)
          |
          |
     CloudWatch (monitors all metrics)
          |
          |
     AWS FIS (injects faults for resilience testing)

## How It Works

1. Set up Locust or JMeter to simulate thousands of concurrent users
2. Direct traffic to AWS Elastic Load Balancer targeting EC2 instances
3. AWS FIS injects faults such as CPU stress and network latency
4. CloudWatch monitors CPU, memory, and response time in real time
5. Auto Scaling Group triggers scale-out when CPU exceeds threshold
6. Results are analyzed to identify bottlenecks and performance limits
7. Optimizations are applied based on test findings

## Results and Impact

Identified and resolved performance bottlenecks before production deployment
Validated Auto Scaling behavior under extreme load conditions
Achieved high availability with zero crashes during simulated traffic surges
Optimized AWS resource allocation reducing infrastructure cost
Ensured seamless user experience under peak demand

## Setup and Deployment

Prerequisites
AWS Account with appropriate IAM permissions
AWS CLI configured with aws configure
Python installed for Locust
Java installed for JMeter

Steps
1. Install Locust: pip install locust
2. Configure locustfile.py with your target AWS endpoint
3. Run stress test: locust -f locustfile.py --host=your-alb-url
4. Monitor results in CloudWatch dashboard
5. Review Auto Scaling activity in EC2 console
6. Analyze bottlenecks and apply optimizations

## Project Structure

aws-stress-testing
locust
  locustfile.py
jmeter
  test-plan.jmx
cloudwatch
  dashboard-config.json
screenshots
  cloudwatch-metrics.png
  asg-activity.png
README.md

## Author

Vinita Baswant
LinkedIn: https://www.linkedin.com/in/vinita-baswant
GitHub: https://github.com/VinitaBaswant
