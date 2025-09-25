# Contributing to Kubernetes Interview Questions

We welcome contributions to make this repository even better! Here's how you can help:

## How to Contribute

### 1. Reporting Issues
- Use the GitHub issue tracker to report bugs or suggest improvements
- Provide clear descriptions and examples
- Include relevant Kubernetes versions and configurations

### 2. Adding New Questions
- Follow the existing format and structure
- Include comprehensive answers with practical examples
- Add relevant YAML manifests and kubectl commands
- Ensure questions are interview-relevant and practical

### 3. Improving Existing Content
- Fix typos, grammar, or formatting issues
- Update outdated information or deprecated features
- Add better examples or explanations
- Improve YAML configurations and best practices

### 4. Code Examples
- Test all kubectl commands and YAML manifests
- Use current Kubernetes versions and best practices
- Include comments explaining complex configurations
- Follow Kubernetes naming conventions

## Submission Guidelines

### Pull Request Process
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test your examples (if applicable)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Content Standards
- **Accuracy**: Ensure all technical information is correct
- **Clarity**: Write clear, concise explanations
- **Completeness**: Include practical examples and use cases
- **Consistency**: Follow the existing format and style
- **Relevance**: Focus on interview-relevant topics

### Question Format
Each question should include:
- Clear, interview-style question
- Comprehensive answer with explanation
- Practical YAML examples (where applicable)
- kubectl commands and outputs
- Visual diagrams (where helpful)
- Follow-up questions or related topics

### Example Contribution
```markdown
## X. Question Title

### Answer:
Brief explanation of the concept.

### Key Points:
- Point 1
- Point 2
- Point 3

### YAML Example:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: example-config
data:
  key: value
```

### Commands:
```bash
kubectl apply -f config.yaml
kubectl get configmaps
```

### Use Cases:
- When to use this approach
- Best practices
- Common pitfalls to avoid
```

## Review Process

All contributions will be reviewed for:
- Technical accuracy
- Clarity and readability
- Consistency with existing content
- Practical value for interview preparation

## Recognition

Contributors will be acknowledged in the repository. Significant contributions may be highlighted in release notes.

## Questions?

Feel free to open an issue for any questions about contributing or reach out through GitHub discussions.

Thank you for helping make this resource better for the community! 🚀