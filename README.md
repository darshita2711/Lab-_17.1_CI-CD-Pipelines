# Lab 1: CI/CD Pipelines Analysis

**Author:** Darshita Vaghela

## 1. The "Why": Business Value of CI/CD

The most important business reason for adopting a CI/CD pipeline is to deliver reliable software faster while reducing manual work and human errors. When developers handle deployments manually, they may forget important steps, which can cause application failures and downtime.

CI/CD automates repetitive tasks such as testing, building, and deploying applications. This allows developers to spend more time creating new features instead of performing manual deployment tasks. It also helps teams release updates more frequently and deliver a better experience to users.

## 2. The "How": Continuous Integration vs. Continuous Deployment

Continuous Integration (CI) is the process of regularly merging code changes into a shared repository. Whenever a developer pushes code or creates a pull request, automated workflows can run tests and check whether the application builds successfully.

Continuous Deployment (CD) takes the process further by automatically releasing code changes to the production environment after they pass the required checks.

The transition happens after the integration stage. CI verifies that the code is working correctly, while Continuous Deployment takes the validated code and releases it to users automatically.

## 3. Tool Comparison

I would recommend GitHub Actions for a small, budget-conscious startup that already uses GitHub.

First, GitHub Actions is directly integrated with GitHub repositories. This makes it easy to create automated workflows whenever developers push code or open pull requests without needing a separate CI/CD platform.

Second, it provides a marketplace with reusable actions and workflow templates. This saves development time because teams can use existing actions instead of building every automation task from scratch.

It also offers a free usage allowance for eligible public and private repositories, making it a practical starting point for a small startup.

## 4. Flexibility vs. Simplicity

Jenkins would be a better choice for a large organization with complex development requirements and multiple technologies.

For example, imagine a company maintaining several applications that use different programming languages, databases, testing tools, and deployment environments. Jenkins offers extensive customization through plugins and pipelines. The team can create complex workflows and connect different tools according to its specific requirements.

Although Jenkins requires more maintenance and server management, its flexibility can be valuable when a company needs complete control over its CI/CD infrastructure.

## 5. Personal Connection

One example is my React REST Countries API project, which I developed using React, TypeScript, Vite, and React Router.

During development, I manually checked the application in the browser after making changes to verify that features such as country searching, filtering, routing, and dark mode were working correctly.

A CI/CD pipeline could automate some of these tasks. For example, GitHub Actions could run build checks and automated tests whenever I push code to GitHub. If all checks pass, the application could automatically deploy to Netlify.

This would help identify errors earlier, reduce repetitive manual work, and make updates more reliable.

## Conclusion

CI/CD pipelines help development teams improve productivity, reduce deployment errors, and deliver software more reliably. GitHub Actions is a practical choice for smaller teams already using GitHub, while Jenkins is useful when advanced customization and control are required.