# Knowledge Base for Data Science OSS

A community-maintained knowledge base for contributors working on our open-source data science, machine learning, and AI projects.

The goal of this repository is to provide a shared, continuously evolving reference for technical knowledge that is useful across projects and should not need to be rediscovered by every contributor or project team.

## Contents

- [Knowledge Base for Data Science OSS](#knowledge-base-for-data-science-oss)
  - [Contents](#contents)
  - [What belongs here](#what-belongs-here)
  - [Relationship to project repositories](#relationship-to-project-repositories)
  - [Documentation site](#documentation-site)
  - [Contributing](#contributing)
  - [Status](#status)

## What belongs here

The knowledge base may include:

- links to essential technical documentation and external resources;
- practical how-to guides;
- reusable code snippets and examples;
- terminology and concept explanations;
- development tools and workflows;
- data science, machine learning, and AI engineering practices;
- testing, documentation, CI/CD, and repository maintenance guidance;
- solutions to recurring development problems;
- project-independent recommendations discovered while working on our OSS projects.

The structure of the knowledge base will evolve together with its content and the needs of contributors.

## Relationship to project repositories

Some documentation is required directly inside individual source-code repositories, including developer setup, contribution guidelines, testing, documentation practices, CI/CD, maintenance, and related project standards.

The [`data_science_project_template_by_faen`](https://github.com/faen/data_science_project_template_by_faen) repository provides the common project structure and baseline documentation for these repositories.

Relevant documentation from the project template will be synchronized with this knowledge base while keeping a clear source of truth for each document.

Project-specific documentation should remain in the corresponding project repository.

## Documentation site

The knowledge base is written primarily in Markdown and published as a documentation website using [MkDocs](https://www.mkdocs.org/).

The repository contains the source Markdown files and `mkdocs.yml` configuration used to build the site.

GitHub Pages deployment and update notifications will be automated through GitHub Actions.

## Contributing

This knowledge base is intended to grow through contributions from the community.

If you discover useful documentation, solve a recurring problem, create a reusable example, or notice that important knowledge is missing, consider adding it to the knowledge base.

Contributions can include both new material and improvements to existing documentation.

Detailed contribution guidelines and the initial knowledge-base structure will be added as the repository develops.

## Status

This repository is currently being initialized.

The initial information architecture, documentation synchronization strategy, MkDocs configuration, GitHub Pages deployment, and contribution workflow are under development.
