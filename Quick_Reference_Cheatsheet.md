# DevOps Quick Reference Cheatsheet

## 🔥 Essential Git Commands

```bash
git clone <url>             # Clone repo
git status                  # Check status
git add .                   # Stage all
git commit -m "msg"         # Commit
git push origin main        # Push
git pull origin main        # Pull
git checkout -b <branch>    # Create & switch branch
git merge <branch>          # Merge
git stash                   # Stash changes
git log --oneline           # View history
```

## 🐳 Essential Docker Commands

```bash
docker build -t <name> .         # Build image
docker run -d -p 8080:80 <img>   # Run container
docker ps                        # List running
docker logs <container>          # View logs
docker exec -it <container> bash # Execute command
docker stop <container>          # Stop
docker system prune              # Cleanup
```

## 🔄 CI/CD Pipeline Stages
1. Source → 2. Build → 3. Test → 4. Security → 5. Deploy → 6. Monitor

## ☁️ Cloud Services
- **AWS**: EC2, S3, RDS, Lambda, ECS
- **Azure**: VMs, Blob Storage, AKS, Functions
- **GCP**: Compute Engine, Cloud Storage, GKE

## 🎯 Key Concepts

**DevOps**: Combines Dev + Ops for faster, reliable delivery

**CI/CD**:
- CI: Merge code frequently, automated tests
- Continuous Delivery: Always deployable, manual approval
- Continuous Deployment: Auto-deploy to production

**IaC**: Infrastructure as Code (Terraform, CloudFormation)

## 🎤 Top Interview Questions

**Q: What is DevOps?**
A: Culture combining development and operations for faster delivery through automation and collaboration

**Q: Docker image vs container?**
A: Image = blueprint (read-only), Container = running instance

**Q: Git merge vs rebase?**
A: Merge = preserves history, Rebase = linear history

**Q: Horizontal vs Vertical scaling?**
A: Horizontal = add servers, Vertical = add resources to existing

## 💡 STAR Method
**S**ituation → **T**ask → **A**ction → **R**esult (use metrics!)

## ✅ Quick Checklist
- [ ] Know DevOps principles
- [ ] Git basics
- [ ] Docker concepts
- [ ] CI/CD pipeline
- [ ] Cloud basics
- [ ] 3-4 STAR examples ready
- [ ] Questions for interviewer

## 🚀 Final Tips
1. Be honest if you don't know
2. Think out loud
3. Use real examples
4. Ask clarifying questions
5. Stay calm and confident

**You've got this! Good luck! 🎊**
