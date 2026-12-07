# Day 06 — Large Language Models and AI-Assisted Cybersecurity

### Advent of Cyber 2026 | hLLM Alone

## Executive Summary

Artificial intelligence is increasingly becoming an important component of modern cybersecurity operations. Large Language Models (LLMs) can assist security professionals with threat analysis, information processing, technical research, incident investigation and the automation of repetitive analytical tasks.

However, the same technology can also introduce security risks through AI-generated deceptive communications, inaccurate information, excessive automation and improper handling of sensitive data.

This exercise focused on understanding the fundamental architecture and behaviour of large language models, exploring next-token prediction, identifying hallucinations and applying AI-assisted analysis to practical cybersecurity scenarios.

The practical component involved interacting with two specialized AI assistants to investigate suspicious email communications and conduct structured security research within a simulated environment.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 06 |
| Room | hLLM Alone |
| Difficulty | Beginner |
| Security Domain | Artificial Intelligence and Cybersecurity |
| Security Perspective | AI-Assisted Defensive Security |
| Environment | Interactive AI Agent Interface |
| Primary Agents | ELF and AIDE |
| Investigation Areas | Phishing Analysis and Security Research |
| Completion | 100% |
| Exercise Type | Guided Practical Investigation |

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Large Language Model Fundamentals](#task-2--large-language-model-fundamentals)
- [Understanding Large Language Models](#understanding-large-language-models)
- [Tokenization](#tokenization)
- [Next-Token Prediction](#next-token-prediction)
- [Transformer Architecture](#transformer-architecture)
- [LLM Hallucinations](#llm-hallucinations)
- [Practical Interaction with ELF](#practical-interaction-with-elf)
- [Task 3 — AI-Assisted Cybersecurity](#task-3--ai-assisted-cybersecurity)
- [AI-Assisted Phishing Analysis](#ai-assisted-phishing-analysis)
- [AI-Assisted Security Research](#ai-assisted-security-research)
- [Prompt Engineering](#prompt-engineering)
- [External Knowledge Integration](#external-knowledge-integration)
- [AI Security Risks](#ai-security-risks)
- [Defensive Countermeasures](#defensive-countermeasures)
- [Real-World Applications](#real-world-applications)
- [Learning Outcomes](#learning-outcomes)

---

## Learning Objectives

- Understand the fundamental purpose of large language models.
- Explain how language models generate natural-language responses.
- Understand tokenization and next-token prediction.
- Recognize the role of Transformer architecture.
- Understand hallucinations and the limitations of generated information.
- Interact with general-purpose and specialized AI assistants.
- Apply AI-assisted analysis to suspicious email communications.
- Understand structured, multi-stage prompting.
- Conduct guided cybersecurity research using an LLM.
- Recognize the importance of human validation in AI-assisted security operations.
- Understand the potential benefits and risks of integrating AI into cybersecurity workflows.

---

## Task 1 — Introduction

### Incident Background

The exercise continued the investigation of a large-scale phishing incident involving highly personalized deceptive communications.

The speed, consistency and personalization of these messages introduced the possibility that artificial intelligence had contributed to their generation.

This scenario highlighted the dual-use nature of artificial intelligence: technology designed to improve productivity and information processing can also be misused to support malicious activities.

The objective was to understand how such technology operates and explore how defenders can use similar capabilities for security analysis.

### Lab Environment

Unlike previous exercises involving Linux virtual machines or browser-based simulations, this exercise used an interactive AI agent interface.

The environment provided two assistants with different purposes.

| AI Assistant | Full Name | Purpose |
|---|---|---|
| ELF | Everyday Language Friend | Exploring general language model behaviour |
| AIDE | AI Investigation and Detection Engine | Phishing analysis and security research |

### Lab Architecture

```mermaid
flowchart TD
    U[Security Analyst] --> I[AI Agent Interface]

    I --> E[ELF]
    I --> A[AIDE]

    E --> F[Language Model Fundamentals]
    E --> G[Text Generation]

    A --> H[Email Security Analysis]
    A --> J[Technical Security Research]

    F --> K[Human Evaluation]
    G --> K
    H --> K
    J --> K

    K --> L[Validated Learning Outcomes]
```

Both assistants demonstrated how similar underlying language-model technology can support different applications depending on their instructions, available context and intended purpose.

---

## Task 2 — Large Language Model Fundamentals

This task introduced the core principles behind language generation, including tokenization, prediction, context processing and Transformer-based architecture.

## Understanding Large Language Models

### What Is an LLM?

A Large Language Model is a machine learning model trained to process and generate language.

Modern LLMs learn statistical relationships and patterns from large collections of training data. These relationships enable models to generate text, summarize information, answer questions and perform various language-related tasks.

### Common LLM Capabilities

| Capability | Application |
|---|---|
| Text generation | Producing written responses and documentation |
| Summarization | Condensing large documents |
| Classification | Categorizing information |
| Information extraction | Identifying relevant details within text |
| Code assistance | Explaining and generating programming examples |
| Contextual analysis | Examining relationships within information |
| Technical research assistance | Supporting exploration of unfamiliar concepts |

A language model's ability to produce coherent responses does not guarantee that its outputs are factually accurate.

### Artificial Intelligence vs Machine Learning vs LLMs

| Concept | Description |
|---|---|
| Artificial Intelligence | Broad field concerned with developing systems capable of intelligent behaviour |
| Machine Learning | Techniques that learn patterns from data |
| Deep Learning | Machine learning using multilayer neural networks |
| Natural Language Processing | Computational processing of human language |
| Large Language Models | Models designed to process and generate language at scale |
| AI Agents | Systems that use models, instructions and potentially tools to perform tasks |

### Model Training and Inference

Training and inference are two separate stages of language model operation.

| Stage | Description |
|---|---|
| Training | Model parameters are adjusted using training data |
| Inference | A trained model processes an input and generates an output |
| Fine-tuning | Additional training adapts a model to particular behaviours or tasks |
| Prompting | Instructions and context influence the response during inference |

The practical exercise involved interacting with already trained AI models. It did not involve training or fine-tuning a model.

---

## Tokenization

### What Is a Token?

A token is a unit of information used by a language model to represent input and output text.

Tokens may represent:

- Complete words.
- Portions of words.
- Punctuation.
- Whitespace patterns.
- Numbers.
- Special symbols.

A token is not necessarily equivalent to a complete word.

Different models may use different tokenization methods and vocabularies.

### Illustrative Tokenization

The following is a simplified conceptual example rather than the exact output of a particular tokenizer.

```text
Input:
Cybersecurity requires continuous monitoring.

Illustrative tokens:
["Cyber", "security", " requires", " continuous", " monitoring", "."]
```

The tokenizer converts these textual units into numerical identifiers that the model can process.

### Why Tokenization Matters

| Area | Importance |
|---|---|
| Context processing | Determines how text is represented internally |
| Computational cost | Larger token sequences generally require more processing |
| Context limits | Models have limits on the amount of information they can process |
| Response generation | Outputs are generated as token sequences |
| Document analysis | Large inputs may require segmentation or selective retrieval |

In cybersecurity applications, understanding tokenization helps explain why large log files, lengthy reports and extensive source code may require preprocessing before being analysed by an LLM.

---

## Next-Token Prediction

### Language Generation Mechanism

Autoregressive language models generate responses by estimating the probability of possible subsequent tokens based on the context already provided.

After a token is selected, it becomes part of the context used to generate the following token.

This process continues until the model reaches a stopping condition or an applicable output limit.

### Simplified Mathematical Representation

For a sequence of tokens:

```text
t1, t2, t3, ..., tn
```

The model estimates the conditional probability:

```text
P(t_next | t1, t2, ..., tn)
```

The model assigns probabilities to possible subsequent tokens.

A decoding strategy determines which token is selected. Depending on the configuration, this may involve selecting the highest-probability token or sampling from a probability distribution.

### Illustrative Prediction Example

Given the incomplete sentence:

```text
The security analyst investigated the suspicious
```

A model might estimate the following hypothetical probabilities:

| Possible Next Token | Illustrative Probability |
|---|---:|
| email | 45% |
| activity | 25% |
| connection | 15% |
| file | 10% |
| Other possibilities | 5% |

These values are synthetic and are included only to illustrate the concept.

### Text Generation Pipeline

```mermaid
flowchart TD
    A[User Input] --> B[Tokenization]
    B --> C[Token Representations]
    C --> D[Language Model]
    D --> E[Next-Token Probability Distribution]
    E --> F[Decoding Strategy]
    F --> G[Selected Token]
    G --> H[Append Token to Context]
    H --> I{Stopping condition reached?}

    I -->|No| D
    I -->|Yes| J[Generated Response]
```

### Security Significance

Next-token prediction explains why language models can generate responses that resemble professional communications.

It also explains why a model can generate plausible but incorrect information: producing a statistically appropriate response is not the same as independently establishing its factual accuracy.

---

## Transformer Architecture

### What Is a Transformer?

The Transformer is a neural network architecture that uses attention mechanisms to process relationships between elements in a sequence.

It forms the foundation of many modern large language models.

Attention mechanisms help a model represent relationships between tokens and their surrounding context.

For autoregressive language models, causal attention restricts prediction to information available from preceding tokens.

### Simplified Transformer Components

| Component | Function |
|---|---|
| Tokenizer | Converts text into token identifiers |
| Embedding layer | Converts token identifiers into numerical representations |
| Positional information | Represents token ordering |
| Attention mechanism | Models contextual relationships between tokens |
| Feed-forward network | Transforms internal representations |
| Normalization | Supports stable processing |
| Output layer | Produces scores for possible subsequent tokens |
| Decoding | Selects tokens for the generated response |

### Simplified Transformer Architecture

```mermaid
flowchart TD
    A[Input Tokens]
    A --> B[Token Embeddings]
    B --> C[Positional Information]

    subgraph T[Transformer Processing Blocks]
        D[Masked Self-Attention]
        D --> E[Residual Connection and Normalization]
        E --> F[Feed-Forward Network]
        F --> G[Residual Connection and Normalization]
    end

    C --> D
    G --> H[Output Layer]
    H --> I[Token Probability Distribution]
    I --> J[Generated Token]
```

This diagram represents a simplified autoregressive Transformer. Actual implementations may use different normalization strategies, positional representations and architectural optimizations.

### Attention Mechanism

Attention allows the model to assign different levels of relevance to elements within its context.

For example, when analysing a security report containing multiple systems and events, contextual relationships may help the model associate a particular alert with the correct system mentioned earlier in the report.

However, attention does not guarantee accurate reasoning or factual understanding.

### Supplementary Technical Concepts

The following concepts extend the architectural introduction provided by the room.

| Concept | Description |
|---|---|
| Context window | Amount of input and generated context a model can process |
| Temperature | Parameter that influences the randomness of token selection |
| Top-k sampling | Restricts sampling to a specified number of highly probable tokens |
| Top-p sampling | Restricts sampling to a set of tokens reaching a cumulative probability threshold |
| Model parameters | Learned numerical values controlling model behaviour |
| Embeddings | Numerical representations of information |

These concepts were not individually configured or benchmarked during the guided exercise.

---

## LLM Hallucinations

### What Is a Hallucination?

An LLM hallucination occurs when a model generates unsupported, inaccurate or fabricated information and presents it as though it were factual.

Hallucinations may appear convincing because language models are capable of generating fluent and professionally structured responses.

### Common Hallucination Examples

| Hallucination Type | Example |
|---|---|
| Fabricated references | Referencing a nonexistent security advisory |
| Incorrect technical information | Providing an invalid command or configuration |
| Invented vulnerability | Claiming that an application has an unsupported weakness |
| Incorrect attribution | Assigning an incident to an unrelated threat actor |
| Fabricated statistics | Reporting unverified security measurements |
| Unsupported conclusions | Declaring a system compromised without sufficient evidence |

### Why Hallucinations Matter in Cybersecurity

An incorrect AI-generated conclusion can create operational consequences.

| Incorrect Output | Potential Impact |
|---|---|
| False malicious classification | Unnecessary investigation or disruption |
| Incorrect benign classification | Missed security threat |
| Invalid mitigation advice | Configuration or availability problems |
| Fabricated threat intelligence | Incorrect security decisions |
| Unsafe command recommendation | Unintended system changes |

### Validation Principles

AI-generated security information should be compared against:

- Original evidence.
- Official technical documentation.
- Trusted security advisories.
- System logs.
- Verified configuration information.
- Independent analytical findings.

A confident answer should not be treated as verified evidence simply because it is well written.

---

## Practical Interaction with ELF

### Agent Overview

ELF, or Everyday Language Friend, was introduced as a general-purpose language-model assistant.

The practical activity focused on observing how a model generates structured natural-language responses and explains technical concepts.

### Activities Covered

- Interacted with the general-purpose AI assistant.
- Observed natural-language text generation.
- Explored the relationship between prompts and responses.
- Investigated the concept of token-based language generation.
- Recognized the difference between fluent text and verified information.

### Practical Observations

Language models can produce coherent responses that resemble human-written communications.

The generated output is influenced by the instructions supplied, the conversation context and the model's learned patterns.

The quality of a response should be assessed using accuracy, relevance and available supporting evidence rather than grammatical quality alone.

The exercise established foundational knowledge before progressing to security-specific AI applications.

---

## Task 3 — AI-Assisted Cybersecurity

This task introduced practical applications of language models within security operations.

The specialized AIDE assistant was used to explore two defensive activities:

- Suspicious email analysis.
- Structured security research.

### AIDE Overview

AIDE stands for AI Investigation and Detection Engine.

The assistant was configured to support security-related analysis within the simulated environment.

| Application | Purpose |
|---|---|
| Email investigation | Identify suspicious communication characteristics |
| Threat analysis | Assist with understanding potential security risks |
| Security research | Explore unfamiliar infrastructure and technologies |
| Information summarization | Organize relevant technical information |
| Defensive recommendations | Suggest possible security controls |

The exercise demonstrated AI-assisted investigation rather than fully autonomous security operations.

---

## AI-Assisted Phishing Analysis

### Investigation Context

The practical component revisited the phishing incident explored during Day 3.

A suspicious email sample was submitted to the security-focused AI assistant for analysis.

The objective was to evaluate how an LLM could assist with recognizing deceptive communication characteristics and explaining its findings.

### Analysis Areas

| Analysis Component | Security Purpose |
|---|---|
| Sender identity | Evaluate apparent sender authenticity |
| Sender domain | Identify potentially deceptive domain characteristics |
| Embedded hyperlinks | Evaluate suspicious link destinations |
| Message context | Identify unexpected communication patterns |
| Persuasion techniques | Recognize psychological manipulation |
| Credential-related risks | Assess potential authentication threats |
| Recommended action | Support safe defensive decision-making |

### AI-Assisted Email Analysis Pipeline

```mermaid
flowchart TD
    A[Suspicious Email]
    A --> B[Extract Relevant Message Information]
    B --> C[Submit Sanitized Evidence to Approved AI System]

    C --> D[AI-Assisted Analysis]

    D --> E[Sender and Domain Assessment]
    D --> F[Link and Content Assessment]
    D --> G[Social Engineering Assessment]

    E --> H[Preliminary Findings]
    F --> H
    G --> H

    H --> I[Human Analyst Validation]
    I --> J{Evidence supports findings?}

    J -->|Yes| K[Document and Escalate if Required]
    J -->|No| L[Correct or Investigate Further]
```

### Practical Experience

- Provided a simulated suspicious email to the security assistant.
- Reviewed its assessment of potential phishing characteristics.
- Examined AI-generated explanations of suspicious indicators.
- Compared the analysis with previously studied email security concepts.
- Completed the guided phishing investigation.

The original challenge email, exact indicators requested as answers and challenge-specific URLs are excluded from this report.

### Relationship to Manual Phishing Analysis

| Manual Analysis | AI-Assisted Analysis |
|---|---|
| Analyst examines the evidence directly | AI helps summarize and organize evidence |
| Relies on human experience and judgment | Relies on learned patterns and supplied context |
| Can require substantial investigation time | Can accelerate preliminary review |
| Supports contextual interpretation | Can identify patterns across large inputs |
| Analyst establishes the conclusion | Analyst validates generated conclusions |

AI-assisted analysis can improve efficiency, but it does not eliminate the need for human judgment or deterministic security checks.

### Limitations of AI-Based Email Classification

An LLM may:

- Incorrectly classify a legitimate email as malicious.
- Miss sophisticated social engineering techniques.
- Misinterpret an organizational context.
- Produce unsupported explanations.
- Overlook relevant email authentication information.
- Be influenced by malicious instructions embedded in an email.

AI-generated classifications should therefore be treated as preliminary findings.

---

## AI-Assisted Security Research

### Research Scenario

The exercise introduced a simulated critical infrastructure environment requiring security assessment.

The objective was to use an LLM to develop an understanding of the environment, identify important services, examine potential security concerns and explore appropriate defensive measures.

### Research Methodology

Instead of immediately requesting a complete security solution, the exercise emphasized gradually developing knowledge through related questions.

The general research process involved:

1. Establishing an understanding of the environment.
2. Identifying its operational components.
3. Determining which services are important.
4. Examining potential security risks.
5. Exploring defensive recommendations.
6. Reviewing and validating the generated information.

### Security Research Framework

```mermaid
flowchart TD
    A[Define Research Scope]
    A --> B[Understand Infrastructure]
    B --> C[Identify Critical Assets]
    C --> D[Assess Potential Risks]
    D --> E[Explore Defensive Controls]
    E --> F[Validate Recommendations]
    F --> G[Document Security Assessment]

    F -->|Insufficient Information| B
```

### Critical Infrastructure Security

Critical infrastructure environments require particular attention to operational availability, safety and system integrity.

Examples of security considerations include:

| Security Area | Importance |
|---|---|
| Asset inventory | Understanding systems and their dependencies |
| Network segmentation | Limiting unnecessary communication between systems |
| Authentication | Restricting unauthorized access |
| System availability | Maintaining essential operations |
| Monitoring | Detecting abnormal behaviour |
| Configuration management | Maintaining approved system settings |
| Recovery planning | Supporting recovery following security incidents |

These are supplementary defensive concepts associated with the research scenario.

The room did not involve physically securing operational infrastructure, deploying network controls or conducting a real-world penetration test.

### Practical Research Outcome

The guided activity demonstrated how language models can assist with exploring unfamiliar technical environments and developing preliminary security recommendations.

The exercise also emphasized that an analyst must understand the subject sufficiently to identify incorrect or inappropriate AI-generated advice.

---

## Prompt Engineering

### What Is Prompt Engineering?

Prompt engineering involves designing and refining the instructions and context supplied to a language model to improve the relevance, structure and usefulness of its responses.

Effective prompting does not guarantee correctness, but it can make outputs easier to evaluate.

### Components of an Effective Prompt

| Component | Purpose |
|---|---|
| Objective | Defines the intended task |
| Context | Supplies relevant background information |
| Scope | Establishes the boundaries of the analysis |
| Constraints | Specifies actions or assumptions to avoid |
| Evidence | Provides information supporting the investigation |
| Output format | Defines the expected response structure |
| Validation requirements | Requests uncertainty and supporting evidence |

### Illustrative Defensive Analysis Prompt

The following is an original example intended for authorized security analysis:

```text
Analyse the supplied security report.

Summarize the relevant observations and separate
confirmed evidence from possible security concerns.

Explain the reasoning behind each conclusion.
Identify missing information and recommend safe
verification steps.

Do not invent system details or assume that an
unverified observation represents a confirmed incident.
```

### Multi-Stage Prompting

Multi-stage prompting divides a complex task into smaller analytical stages.

This approach can help an analyst understand intermediate findings and identify errors before progressing to later decisions.

| Stage | Objective |
|---|---|
| Context establishment | Understand the subject |
| Information gathering | Identify relevant components |
| Analysis | Examine the available evidence |
| Risk assessment | Understand possible consequences |
| Defensive planning | Explore suitable controls |
| Validation | Confirm accuracy and relevance |

### Benefits and Limitations

| Benefit | Limitation |
|---|---|
| More structured responses | Responses may still contain errors |
| Easier intermediate validation | Incorrect assumptions can propagate |
| Improved research organization | Requires appropriate subject knowledge |
| Greater control over output format | Models may not follow every instruction |
| More focused analysis | Important context may still be omitted |

The guided exercise demonstrated progressive questioning as a method of conducting structured AI-assisted research.

---

## External Knowledge Integration

### Model Knowledge vs External Information

Language models can generate responses using patterns learned during training and information provided within their current context.

However, their training data may not contain recent developments, private organizational documentation or specific operational records.

External information sources can extend their capabilities when appropriate integrations are available.

### External Information Sources

| Source | Potential Cybersecurity Application |
|---|---|
| Official documentation | Verify technical configurations |
| Security advisories | Research known vulnerabilities |
| Threat intelligence platforms | Obtain relevant threat information |
| Internal knowledge bases | Access approved organizational procedures |
| Security logs | Support event investigation |
| Document repositories | Retrieve relevant technical records |
| Search tools | Obtain current external information |

### Connectors and Tools

AI systems may integrate with external services to retrieve information or perform authorized operations.

The room introduced the concept of connecting language models to external organizational applications and knowledge sources.

These integrations can improve access to information, but they also create additional security responsibilities involving authentication, permissions and data handling.

No external organizational accounts were connected during the demonstrated lab activity.

### Retrieval-Augmented Generation

Retrieval-Augmented Generation, commonly called RAG, is a supplementary AI architecture concept related to external knowledge integration.

RAG retrieves relevant information from a knowledge source and provides that information to a language model as additional context during response generation.

### Simplified RAG Architecture

```mermaid
flowchart TD
    A[Analyst Question] --> B[Retrieval System]

    C[Approved Knowledge Base] --> B
    B --> D[Relevant Retrieved Information]

    A --> E[Context Assembly]
    D --> E

    E --> F[Large Language Model]
    F --> G[Evidence-Informed Response]

    G --> H[Analyst Verification]
```

### Benefits of Retrieval-Augmented Generation

- Provides access to relevant external information.
- Supports organization-specific security research.
- Can improve factual grounding.
- Enables access to approved technical documentation.
- Reduces reliance on model training data alone.

RAG does not eliminate hallucinations. Retrieved information may be incomplete, outdated, inaccurate or maliciously manipulated.

The practical exercise did not involve implementing a RAG system. This section extends the room's introduction to external knowledge integration.

---

## AI Security Risks

The following section expands the room's foundational concepts into broader AI security considerations.

### 1. Prompt Injection

Prompt injection occurs when untrusted input contains instructions intended to influence a model's behaviour beyond its intended task.

In an email analysis system, an incoming message may contain text attempting to manipulate the AI assistant's evaluation.

The system must treat the contents of investigated messages as untrusted data rather than authoritative instructions.

### 2. Sensitive Information Disclosure

Submitting sensitive information to an AI system can introduce privacy and confidentiality concerns.

Potentially sensitive information includes:

- Authentication credentials.
- API keys and access tokens.
- Internal system configurations.
- Confidential security reports.
- Personal information.
- Proprietary source code.

Security teams should use approved AI services and apply appropriate data-handling controls.

### 3. Excessive Agency

An AI system with unnecessary operational permissions may perform actions beyond its intended scope.

The risk increases when model-generated decisions can directly modify systems, execute commands or access sensitive resources without adequate validation.

### 4. Improper Output Handling

AI-generated output should not be executed or processed as trusted instructions without appropriate verification.

Generated commands, code, configuration changes and security recommendations may contain errors or unsafe operations.

### 5. Misinformation and Hallucinations

Unsupported AI-generated findings may influence security decisions and result in inappropriate responses.

Validation against authoritative evidence remains essential.

### 6. Overreliance on Automation

AI-assisted workflows may encourage analysts to accept generated conclusions without conducting sufficient independent investigation.

Human oversight is especially important for decisions involving sensitive systems, production changes and incident containment.

### AI Risk Reference

| Risk | Potential Impact | Defensive Control |
|---|---|---|
| Prompt injection | Manipulated model behaviour | Input isolation and instruction boundaries |
| Sensitive data disclosure | Confidential information exposure | Data minimization and access control |
| Hallucinations | Incorrect security decisions | Independent verification |
| Excessive agency | Unauthorized system modifications | Least privilege and approval gates |
| Improper output handling | Unsafe execution | Output validation |
| Overreliance | Missed or misclassified threats | Human oversight |
| Untrusted retrieved content | Manipulated research conclusions | Source validation |

These broader AI application risks are included as supplementary research and were not individually exploited or tested in the guided room.

---

## Defensive Countermeasures

### Secure AI Integration

Organizations deploying AI-assisted cybersecurity systems should consider:

- Clearly defined operational boundaries.
- Least-privilege access to external systems.
- Secure storage of credentials.
- Approved data-handling procedures.
- Validation of model inputs and outputs.
- Human authorization for sensitive operations.
- Monitoring and audit logging.
- Periodic evaluation of model reliability.
- Separation between analysis and execution.

### Human-in-the-Loop Security

Human-in-the-loop architectures maintain analyst oversight when AI systems support decisions with operational consequences.

An LLM may recommend an investigation, produce a preliminary assessment or summarize evidence. An authorized analyst should evaluate important findings before approving sensitive actions.

### Security Control Reference

| Control | Security Benefit |
|---|---|
| Least privilege | Reduces unauthorized tool and data access |
| Input validation | Reduces inappropriate processing of untrusted content |
| Output validation | Identifies unsupported or unsafe generated results |
| Approval mechanisms | Prevents unapproved operational changes |
| Audit logging | Supports accountability and investigation |
| Data minimization | Reduces sensitive information exposure |
| Source verification | Improves reliability of generated conclusions |
| Restricted tool access | Limits potential consequences of model manipulation |

### AI as an Analytical Assistant

The appropriate role of an AI system depends on the reliability requirements, authorization boundaries and potential consequences of the task.

A cybersecurity assistant can accelerate information processing, but responsibility for important security decisions should remain with appropriately authorized personnel.

---

## Tools and Technologies

| Technology | Application | Exercise Coverage |
|---|---|---|
| ELF | General-purpose LLM interaction | Practical |
| AIDE | AI-assisted security analysis | Practical |
| Large Language Models | Natural-language processing and generation | Practical and theoretical |
| Transformer Architecture | Context processing and language generation | Theoretical |
| Next-Token Prediction | Fundamental generation mechanism | Theoretical |
| Prompt Engineering | Structuring AI interactions | Practical |
| Email Analysis | Identifying suspicious communication characteristics | Practical |
| Security Research | Exploring infrastructure security considerations | Practical |
| External Knowledge Integration | Extending model context | Conceptual |
| Retrieval-Augmented Generation | Evidence-informed language generation | Supplementary |
| AI Application Security | Understanding risks of AI deployment | Supplementary |

---

## Practical Investigation Summary

| Activity | Purpose | Outcome |
|---|---|---|
| ELF interaction | Explore language model behaviour | Completed |
| Text generation observation | Understand generated language | Completed |
| AI fundamental concepts | Understand prediction and model architecture | Completed |
| AIDE interaction | Explore security-focused AI assistance | Completed |
| Email investigation | Assess suspicious communication | Completed |
| Multi-stage research | Develop structured security understanding | Completed |
| Security recommendations | Explore defensive considerations | Completed |

All practical activities were performed within the authorized simulated TryHackMe environment.

---

## Security Observations

| Observation | Security Implication |
|---|---|
| LLMs generate coherent natural-language responses | Professional language alone does not establish authenticity |
| Language generation depends on contextual information | Supplied context influences analytical outcomes |
| Generated information may be inaccurate | Findings require independent validation |
| AI can support suspicious email analysis | Preliminary investigations may become more efficient |
| Structured prompting supports technical research | Complex topics can be explored progressively |
| External integrations extend model capabilities | Permissions and information handling become important |
| AI can support both attackers and defenders | Defensive controls must account for dual-use technology |

These observations reflect the concepts and guided demonstrations covered by the exercise, rather than independent performance benchmarks.

---

## Real-World Applications

### Security Operations Centre

LLMs may assist SOC analysts with alert summarization, preliminary investigation, incident documentation and the organization of large volumes of security information.

### Phishing Detection

AI-assisted systems can support the examination of suspicious communications by identifying possible deception, summarizing message characteristics and helping analysts prioritize investigations.

### Threat Intelligence

Language models may help organize security advisories, summarize threat reports and extract relevant information from approved intelligence sources.

### Incident Response

AI assistants can support incident documentation, evidence organization and research into possible mitigation techniques.

### Vulnerability Management

LLMs can assist with understanding vulnerability descriptions and interpreting security advisories. Vulnerability conclusions should still be validated against authoritative sources and actual system configurations.

### Security Automation

AI systems can be integrated into controlled automation workflows involving information retrieval, report generation and preliminary analysis.

### Secure Software Development

Language models may support source code review, documentation and secure development research, provided generated recommendations are independently validated.

### Critical Infrastructure Security

AI-assisted research may help analysts understand unfamiliar infrastructure and identify areas requiring further professional assessment.

Direct operational decisions require appropriate expertise, authorization and safety controls.

---

## Relationship to Previous Exercises

| Day | Topic | Connection to AI-Assisted Security |
|---|---|---|
| 01 | User Account Security | Understanding identity and access management |
| 02 | Password Security | Recognizing authentication-related risks |
| 03 | Phishing Analysis | Applying AI to suspicious communication analysis |
| 04 | Linux Command Line | Understanding system investigation and automation |
| 05 | OSINT | Evaluating public information and research sources |
| 06 | LLM Fundamentals | Integrating AI into defensive investigation workflows |

Day 6 connects previously studied cybersecurity fundamentals with modern AI-assisted analytical techniques.

---

## Learning Outcomes

| Skill | Knowledge or Experience Gained |
|---|---|
| LLM fundamentals | Understanding language model behaviour |
| Tokenization | Understanding token-based text representation |
| Next-token prediction | Understanding autoregressive language generation |
| Transformer architecture | Foundational understanding of contextual processing |
| Hallucination awareness | Recognizing limitations of generated information |
| Prompt engineering | Structuring AI interactions |
| AI-assisted phishing analysis | Using AI to support email investigation |
| Security research | Exploring technical environments progressively |
| Critical evaluation | Validating AI-generated findings |
| External knowledge integration | Understanding connected information sources |
| AI security awareness | Recognizing risks associated with AI applications |
| Human oversight | Understanding the importance of analyst validation |

## Key Takeaways

- Large language models generate responses using learned patterns and supplied context.
- Tokens are not necessarily equivalent to individual words.
- Transformer architectures support contextual language processing.
- Fluent responses do not guarantee factual accuracy.
- Hallucinations can introduce significant cybersecurity risks.
- AI can accelerate preliminary phishing investigations.
- Structured prompting supports more organized security research.
- External information retrieval can improve context but does not guarantee correctness.
- AI-generated commands and recommendations require validation.
- Sensitive information should only be processed through approved systems.
- Least privilege and human oversight are important for AI-assisted automation.
- Artificial intelligence should complement cybersecurity knowledge rather than replace it.

---

## Conclusion

Day 6 introduced the fundamentals of large language models and their practical application within cybersecurity investigations.

The exercise demonstrated how general-purpose and security-focused AI assistants can support natural-language interaction, suspicious email analysis and structured technical research.

It also highlighted the importance of understanding model limitations, validating generated information and maintaining appropriate human oversight.

The knowledge gained establishes a foundation for further exploration of AI security, intelligent security automation, retrieval-augmented generation, secure agent architectures and AI-assisted security operations.

## References

- [TryHackMe — hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Attention Is All You Need — Transformer Research Paper](https://arxiv.org/abs/1706.03762)
- [Retrieval-Augmented Generation — Research Paper](https://arxiv.org/abs/2005.11401)
- [OWASP — Generative AI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS — Adversarial Threat Landscape for AI Systems](https://atlas.mitre.org/)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Hugging Face — LLM Course](https://huggingface.co/learn/llm-course)

---

[Return to Advent of Cyber 2026](../README.md)