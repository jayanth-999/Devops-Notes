# DevOps Interview Practice Questions

## 📝 Technical Questions

### DevOps Fundamentals

**1. What is DevOps and why is it important?**
<details>
<summary>Answer</summary>

DevOps is a cultural and technical movement combining software development and IT operations to deliver software faster and more reliably.

**Importance**:
- Reduces time to market
- Improves deployment frequency
- Lowers failure rate
- Shortens recovery time
- Enhances team collaboration
</details>

**2. Explain CI/CD pipeline**
<details>
<summary>Answer</summary>

**CI (Continuous Integration)**: Developers merge code frequently, automated builds and tests run

**CD (Continuous Delivery)**: Code always deployable, manual approval for production

**CD (Continuous Deployment)**: Automatic deployment to production

**Pipeline Stages**: Source → Build → Test → Security → Deploy → Monitor
</details>

**3. What is Infrastructure as Code?**
<details>
<summary>Answer</summary>

Managing infrastructure through code instead of manual processes.

**Benefits**:
- Version controlled
- Reproducible
- Automated
- Self-documenting
- Consistent environments

**Tools**: Terraform, CloudFormation, Ansible, Pulumi
</details>

---

### Git & Version Control

**4. Difference between git pull and git fetch?**
<details>
<summary>Answer</summary>

- **git fetch**: Downloads changes but doesn't merge
- **git pull**: Downloads and merges changes (fetch + merge)
</details>

**5. Git merge vs git rebase?**
<details>
<summary>Answer</summary>

- **Merge**: Creates merge commit, preserves complete history
- **Rebase**: Linear history, rewrites commits, cleaner but changes history
</details>

**6. How to resolve merge conflicts?**
<details>
<summary>Answer</summary>

1. Run `git status` to identify conflicted files
2. Open files and find conflict markers (<<<<, ====, >>>>)
3. Manually resolve conflicts
4. Remove conflict markers
5. `git add` resolved files
6. `git commit` to complete merge
</details>

---

### Docker & Containers

**7. What are the advantages of Docker?**
<details>
<summary>Answer</summary>

- **Consistency**: Same environment everywhere
- **Isolation**: Applications run independently
- **Portability**: Run anywhere Docker is installed
- **Efficiency**: Lightweight, fast startup
- **Scalability**: Easy horizontal scaling
- **Version Control**: Images can be versioned
</details>

**8. Docker image vs container?**
<details>
<summary>Answer</summary>

- **Image**: Read-only template with application code and dependencies
- **Container**: Running instance of an image
</details>

**9. What is Docker Compose?**
<details>
<summary>Answer</summary>

Tool for defining and running multi-container applications using YAML files.

**Use cases**:
- Multi-container apps (web + database)
- Development environments
- Testing environments
</details>

**10. How to optimize Docker images?**
<details>
<summary>Answer</summary>

- Use minimal base images (Alpine)
- Multi-stage builds
- Minimize layers
- Use .dockerignore
- Combine RUN commands
- Clear package cache
- Order instructions from least to most frequently changing
</details>

---

### CI/CD

**11. What is Jenkins?**
<details>
<summary>Answer</summary>

Open-source automation server for CI/CD.

**Features**:
- Monitors version control
- Triggers builds on changes
- Runs tests
- Deploys applications
- Extensive plugin ecosystem
- Pipeline as code (Jenkinsfile)
</details>

**12. How do you handle failed deployments?**
<details>
<summary>Answer</summary>

- **Automated Rollback**: Revert to previous version
- **Blue-Green Deployment**: Keep old version running
- **Canary Deployment**: Deploy to subset first
- **Feature Flags**: Disable features without redeploying
- **Monitoring**: Detect issues quickly
- **Post-Mortem**: Analyze and improve
</details>

---

### Cloud & Infrastructure

**13. Horizontal vs Vertical scaling?**
<details>
<summary>Answer</summary>

- **Vertical (Scale Up)**: Add more resources (CPU, RAM) to existing servers
  - Limited by hardware
  - May require downtime
  
- **Horizontal (Scale Out)**: Add more servers
  - Better for high availability
  - Unlimited scaling potential
  - Requires load balancing
</details>

**14. What is a Load Balancer?**
<details>
<summary>Answer</summary>

Distributes incoming traffic across multiple servers.

**Benefits**:
- Improves availability
- Prevents overload
- Enables horizontal scaling
- Health checks and failover
- SSL termination
- Zero-downtime deployments
</details>

**15. Name key AWS services for DevOps**
<details>
<summary>Answer</summary>

- **Compute**: EC2, ECS, EKS, Lambda
- **Storage**: S3, EBS, EFS
- **Database**: RDS, DynamoDB
- **Networking**: VPC, Route 53, CloudFront, ELB
- **CI/CD**: CodePipeline, CodeBuild, CodeDeploy
</details>

---

### Kubernetes

**16. What is Kubernetes?**
<details>
<summary>Answer</summary>

Container orchestration platform for automating deployment, scaling, and management of containerized applications.

**Key Components**:
- Pod: Smallest unit
- Deployment: Manages pods
- Service: Exposes pods
- ConfigMap: Configuration
- Secret: Sensitive data
</details>

**17. What is a Kubernetes Pod?**
<details>
<summary>Answer</summary>

Smallest deployable unit in Kubernetes. Can contain one or more containers that share network and storage.
</details>

---

### Monitoring & Troubleshooting

**18. How do you troubleshoot production issues?**
<details>
<summary>Answer</summary>

1. **Identify**: Check dashboards, logs, alerts
2. **Assess Impact**: Determine affected users
3. **Gather Info**: Collect logs and metrics
4. **Isolate**: Narrow down to specific component
5. **Fix**: Apply hotfix or rollback
6. **Verify**: Confirm resolution
7. **Document**: Record incident
8. **Post-Mortem**: Prevent recurrence
</details>

**19. What metrics would you monitor?**
<details>
<summary>Answer</summary>

- **Application**: Response time, error rate, throughput
- **Infrastructure**: CPU, memory, disk, network
- **Database**: Query performance, connections
- **User**: Active users, session duration
- **Business**: Transactions, conversions
</details>

---

### Security

**20. DevOps security best practices?**
<details>
<summary>Answer</summary>

**Code**:
- Never commit secrets
- Dependency scanning
- Code reviews
- SAST tools

**Containers**:
- Scan for vulnerabilities
- Minimal base images
- Run as non-root
- Trusted registries

**Infrastructure**:
- Least privilege
- Encryption (rest & transit)
- Network segmentation
- MFA
</details>

---

## 🎭 Behavioral Questions

**21. Describe a time you improved a deployment process**
<details>
<summary>STAR Example</summary>

**S**: Manual deployments took 2-3 hours with frequent errors

**T**: Needed to automate and reduce deployment time

**A**: 
- Implemented Jenkins CI/CD pipeline
- Containerized with Docker
- Added automated testing
- Implemented blue-green deployment

**R**: Reduced time to 15 minutes, eliminated errors, increased frequency from weekly to daily
</details>

**22. How do you handle disagreements with team members?**
<details>
<summary>Example Answer</summary>

- Listen to understand their perspective
- Share my viewpoint with evidence
- Focus on the problem, not the person
- Look for common ground
- Run proof of concept if needed
- Defer to team lead if no consensus
- Goal: Best solution for project
</details>

**23. Describe a challenging technical problem you solved**
<details>
<summary>STAR Example</summary>

**S**: Application crashed randomly under high load

**T**: Needed to identify and fix the issue

**A**:
- Analyzed logs and found memory leaks
- Used profiling tools
- Found unclosed database connections
- Implemented connection pooling
- Added monitoring

**R**: Improved stability, learned importance of resource management
</details>

**24. Tell me about a time you failed**
<details>
<summary>Example Answer</summary>

**S**: Deployed a change that broke production

**T**: Needed to restore service quickly

**A**:
- Immediately rolled back
- Investigated root cause
- Found missing environment variable
- Implemented better testing
- Added deployment checklist

**R**: Service restored in 10 minutes, prevented future issues, learned importance of staging environment parity
</details>

---

## 🎯 Scenario-Based Questions

**25. Your deployment is failing. How do you debug?**
<details>
<summary>Answer</summary>

1. Check deployment logs
2. Verify environment variables
3. Check resource availability (CPU, memory, disk)
4. Verify network connectivity
5. Check dependencies (database, APIs)
6. Review recent changes
7. Compare with working environment
8. Check permissions and credentials
</details>

**26. Application is slow in production. How do you investigate?**
<details>
<summary>Answer</summary>

1. Check monitoring dashboards
2. Analyze application logs
3. Review database query performance
4. Check infrastructure metrics (CPU, memory)
5. Analyze network latency
6. Review recent deployments
7. Check for resource contention
8. Use APM tools for profiling
</details>

**27. How would you migrate an application to the cloud?**
<details>
<summary>Answer</summary>

1. **Assess**: Analyze current architecture
2. **Plan**: Choose cloud provider and services
3. **Design**: Design cloud architecture
4. **Prepare**: Set up cloud infrastructure
5. **Migrate**: Move data and applications
6. **Test**: Thoroughly test in cloud
7. **Cutover**: Switch traffic to cloud
8. **Optimize**: Monitor and optimize costs
</details>

---

## 💬 Questions to Ask Interviewer

### About the Role
1. What does a typical day look like?
2. What are the immediate priorities?
3. What tools does the team use?
4. How is the team structured?

### About the Team
1. How large is the DevOps team?
2. How does the team collaborate?
3. What is the on-call rotation?
4. How is knowledge shared?

### About the Company
1. What is the deployment frequency?
2. What are the biggest technical challenges?
3. How does the company approach DevOps culture?
4. What learning opportunities exist?

### About Process
1. What does code review look like?
2. How are incidents handled?
3. What is the testing strategy?
4. How are infrastructure changes managed?

---

## ✅ Practice Tips

1. **Read questions out loud**: Practice articulating answers
2. **Time yourself**: Keep answers concise (2-3 minutes)
3. **Use STAR method**: For behavioral questions
4. **Be specific**: Use real examples from your experience
5. **Think out loud**: Show your problem-solving process
6. **Ask clarifying questions**: Don't make assumptions
7. **Be honest**: If you don't know, explain how you'd find out

---

## 🚀 Good Luck!

Remember: You have 3+ years of DevOps experience. Be confident and showcase your expertise!
