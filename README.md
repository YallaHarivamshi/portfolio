# Yalla Harivamshi — AWS Cloud & DevOps Portfolio

A responsive static portfolio website built with HTML, CSS and JavaScript.

## Before publishing
1. Replace `assets/profile-photo.jpg` with your own professional portrait. Keep the filename exactly `profile-photo.jpg`.
2. Add your latest resume PDF to `assets/Yalla-Harivamshi-Resume.pdf`. The Download resume button is already linked to this exact filename.
3. Check every project description and add direct repository links to the relevant GitHub repositories. The current project links point to your GitHub profile, not individual repositories.
4. Confirm that the phone number, email, education, CGPA and public links are correct before publishing. This site is public.

## Publish with GitHub Pages
1. Sign in to GitHub and create a **new public repository** named `portfolio`.
2. On your computer, unzip this folder. Upload the contents of `aws-devops-portfolio` (the `index.html`, `style.css`, `script.js`, `assets` folder and this README) to the repository root. Do not upload only the outer folder.
3. Open the repository → **Settings** → **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait a few minutes. Your site should be available at:
   `https://YallaHarivamshi.github.io/portfolio/`
7. Open the link in an incognito/private browser to confirm it is publicly viewable.

## Updating the site
Edit the relevant files and upload/commit the changes to the `main` branch. GitHub Pages republishes automatically.

## Privacy note
Anything added to this public site can be viewed and copied by anyone. Only publish contact details you are comfortable sharing publicly. Never publish passwords, API keys, private documents or identity documents.


## Featured project added: CloudCart
CloudCart is presented as a hands-on Kubernetes microservices training implementation. The portfolio entry describes a React frontend, API Gateway, 10 backend business services, Docker, kOps/Kubernetes, NGINX Ingress, AWS Load Balancer, MySQL StatefulSet with persistent storage, Redis, Prometheus and Grafana.

Before publishing the project entry, upload your implementation to a GitHub repository and replace the repository placeholder in `index.html` with that repository URL. Add a live demo URL and screenshots only after you have verified that they work. Do not publish cluster credentials, Kubernetes Secrets, database passwords, API keys or private infrastructure details.


## Featured project added: AI-Powered CI/CD Failure Analysis Pipeline

The portfolio now includes an AI-assisted DevSecOps pipeline using GitHub, Jenkins on a kOps-managed Kubernetes cluster, dynamic Kubernetes build agents, Node.js tests, Kaniko image builds, Trivy vulnerability scanning, Kubernetes deployment, local Ollama (TinyLlama) failure analysis, Slack alerts, Prometheus and Grafana. The security gate is configured to stop deployment when HIGH or CRITICAL image vulnerabilities are detected. The failure path collects pipeline logs, generates a root-cause report with evidence and recommended fixes, and sends the report to Slack.

Before publishing, add the actual GitHub repository URL and verified screenshots. The project notes currently do not provide a personal repository URL for this project, so the website intentionally displays a repository placeholder rather than linking to an unrelated profile. Keep all credentials in Jenkins Credentials or another secret manager; never commit tokens, passwords or Slack webhook URLs.
