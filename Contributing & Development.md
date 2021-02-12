## Contributing
Found a typo in the documentation or interested in fixing a bug? Then by all means submit an issue or pull request.
Please contribute using [Github Flow](https://guides.github.com/introduction/flow/). Create a branch, add commits, and [open a pull request](https://github.com/KubeHelper/kubehelper/compare/).

### Pull Requests
When submitting a pull request:

- Clone the repo.
- Create a branch off of master and give it a meaningful name (e.g. my-awesome-new-feature).
- Open a pull request on GitHub and describe the feature or fix.

### Support

You found a bug, want an improvement or a new feature, use these issues:  
💥 &nbsp; [Enhancement Request](https://github.com/KubeHelper/kubehelper/issues/new?labels=kind:Enhancement&amp;template=ENHANCEMENT_REQUEST.md)  
🚀 &nbsp; [New Feature Request](https://github.com/KubeHelper/kubehelper/issues/new?labels=kind:Feature&amp;template=FEATURE_REQUEST.md)  
🐞 &nbsp; [Bug Report](https://github.com/KubeHelper/kubehelper/issues/new?labels=kind:Bug&amp;template=BUG_REPORT.md)  
❓ &nbsp; [Support Request](https://github.com/KubeHelper/kubehelper/issues/new?labels=kind:Support&amp;template=SUPPORT_REQUEST.md)  
🤓 &nbsp; [Be a contributor](https://github.com/KubeHelper/kubehelper/issues/new?labels=kind:Enhancement&amp;template=ENHANCEMENT_REQUEST.md)  
⭐ &nbsp; [Help the project => RATE US](https://github.com/KubeHelper/kubehelper/stargazers)  
📢 &nbsp; [Slack](https://kubehelper.slack.com)

## Development
For development you need a kubernetes cluster, knowledge of Java and Spring Boot.

For run application locally, you need to add VM Options. This fix [javax.net.ssl.SSLHandshakeException Bug: ](https://github.com/kubernetes-client/java/issues/893#issuecomment-617509920)
```shell script
-Djdk.tls.client.protocols=TLSv1.2    
```  