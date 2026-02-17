# 17-02-2026
## Helm basics

### So what is Helm ?
- Think of Helm as a package manager for Kubernetes. Helm is the best way to find, share, and use software built for Kubernetes. It is a release management and rollback system.

### Three big concepts of helm 
- Chart → A Helm package containing all Kubernetes manifests needed to deploy an application (like a software installer).
- Repository → A storage location where Helm charts are published and shared (like an app store for charts).
- Release → A running instance of a chart inside a Kubernetes cluster. Installing the same chart multiple times creates multiple releases, each independent.

- In simple terms: Chart = package → Repository = store → Release = installed app instance

### how to create a Helm chart ? What is the structure of basic Helm chart directory ?
- You can create a Helm chart using the `helm create` command. 
- The basic directory structure includes the `Chart.yaml`, `values.yaml`, `templates/`, and optionally the `values/` and `charts/` directories.

### How Helm charts simplify the deployments ?
- Helm addresses the complexity of managing many config files by allowing you to consolidate them into a single package, known as a Helm chart. 
- Using a templating system, a Helm chart aggregates all the necessary Kubernetes files into one package, making it easier to manage deployments.
- By simply modifying a values file, you can seamlessly manage different environments such as production, staging, or testing.

### Which Helm repository to use today to store and access your Helm charts?
- When you prepare or deploy a Helm chart, storing it in a repository allows your Kubernetes cluster to fetch the chart during deployment. 
- Most repository solutions come with built-in versioning, meaning you can maintain multiple versions of the same chart (like version 1, version 2, etc.), which is especially useful for rolling back to a previous state or upgrading as necessary.
- Some popular storage options for Helm charts include: 
   - JFrog Artifactory
   - Amazon S3
   - cloudsmith

### What is a Helm hook, and when might you use one?
- A Helm hook is a way to perform actions at specific points in the Helm lifecycle, such as before or after a release is installed, upgraded, or deleted. Hooks are useful for tasks like database migrations or certificate issuance.  



