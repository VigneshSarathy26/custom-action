# GitHub Custom Actions

Welcome to this repository for exploring and building GitHub Custom Actions. Actions are individual tasks that you can combine to create complex workflows and automate your development lifecycle.

## Overview

GitHub Actions allow you to build, test, and deploy code directly from GitHub. You can create your own custom actions or use and customize actions shared by the GitHub community.

> [!NOTE]
> To share your custom actions with the community, your repository must be public.

## Types of Custom Actions

You can build three types of custom actions depending on your requirements:

### 1. Docker Container Actions
Docker actions package your code with its environment, making it a reliable way to run logic across different systems.
- **Pros:** Consistent environment, isolated dependencies.
- **Cons:** Slower startup than JavaScript, only runs on **Linux**.

### 2. JavaScript Actions
JavaScript actions run directly on the GitHub runner machine, making them faster than Docker actions.
- **Pros:** High performance, cross-platform support.
- **Cons:** Requires dependencies to be bundled or installed.

### 3. Composite Actions
A composite action allows you to combine multiple workflow steps within one action. You can bundle multiple `run` commands into a single reusable step.
- **Pros:** Simplifies workflows, no complex environment setup.
- **Cons:** Limited to shell commands and existing actions.

## Action Compatibility Matrix

| Action Type       | Linux | macOS | Windows |
| :---------------- | :---: | :---: | :-----: |
| Docker Container  |   ✓   |   ✕   |    ✕    |
| JavaScript        |   ✓   |   ✓   |    ✓    |
| Composite Actions |   ✓   |   ✓   |    ✓    |

---

## Resources & References

- [Official GitHub Starter Workflows](https://github.com/actions/starter-workflows)
- [Creating a Custom Action (Docs)](https://docs.github.com/en/actions/creating-actions)
