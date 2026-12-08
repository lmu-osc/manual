# LRZ GitLab

Code

The LMU Open Science Center’s LRZ GitLab Group

## Overview

The LRZ (Leibniz Supercomputing Centre) hosts an instance of GitLab for LMU and several other member institutions in Munich. The LMU Open Science Center maintains a group on this instance where we host code and documentation repositories that are primarily related to our server infrastructure.

## What’s Hosted Here

The group contains repositories for the **OSC Bibliometrics project** as well as a **server-admin-howto** repository that documents the setup and maintenance of our Nginx and Pretix configurations. Since the LRZ GitLab is not public-facing — only logged-in members can view its contents — most of this content is intended for internal use and is not relevant to the public.

## Access

You will likely only need to access this GitLab instance if you are working on the services covered in the `server-admin-howto` repo or contributing to the Bibliometrics project. If you need access, please ask Felix or Malika to add you to the group with at least **Developer** permissions (or **Owner** permissions if you need to manage the repositories).

You can log in using your LMU SSO credentials at the following URL:

<https://gitlab.lrz.de/lmu-open-science-center/>

## How-To Guides

### Import a Public Repository

1.  Select *New project \> Import project \> Repository by URL*.
2.  Enter the repository URL (e.g., `https://github.com/lmu-osc/research-project-template.git`) and leave *Username* and *Password* empty. If a password manager fills them in, the import fails.

The *GitHub* import option only works after connecting your GitHub account, so for a one-time copy, *Repository by URL* is simpler.

> **Read the GitLab docs:** [Migrate through a Git URL](https://docs.gitlab.com/user/import/third_party_systems/repo_by_url/).

### Set Up Group Project Templates

1.  Create a subgroup for your templates (any name, e.g. `templates`) and add the template projects to it (on GitLab, a project is a repository).
2.  In the group’s *Settings \> General \> Custom project templates*, select this subgroup (requires the *Owner* role).

Group members then find the templates under *New project \> Create from template \> Group*.

In template READMEs, write placeholders in square brackets (`[projectname]`): GitLab hides text in angle brackets.

> **Read the GitLab docs:** [Custom project templates for groups](https://docs.gitlab.com/user/group/custom_project_templates/).

Back to top
