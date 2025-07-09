# Load Testing NestJS APIs Using K6 on AWS EC2

## 📌 Overview
This guide explains how to perform load testing on a NestJS API backend using K6 from an AWS EC2 instance. It helps simulate concurrent users, measure API performance, and identify bottlenecks.

## ⚙️ Tools & Technologies

| Tool     | Purpose                |
|----------|------------------------|
| K6       | Load testing CLI tool  |
| NestJS   | Backend API under test |
| AWS EC2  | Host where the test is executed |

## ✅ Prerequisites
- EC2 instance with K6 installed
- UAT API endpoint (accessible from EC2)
- Valid Bearer token and API key
- Basic understanding of HTTP request/response
