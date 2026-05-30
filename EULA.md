# AI Review and Commit End User License Agreement

Last updated: May 30, 2026

This End User License Agreement ("EULA") is a legal agreement between you, either as an individual or an entity ("You"), and the plugin developer/vendor ("Developer", "we", "us", or "our") for the JetBrains IDE plugin named **AI Review and Commit** (the "Plugin").

The Developer of the Plugin is **甲木庚金**, email: **15620954631@163.com**.

By installing, accessing, or using the Plugin, You agree to this EULA. If You do not agree to this EULA, do not install or use the Plugin.

JetBrains s.r.o., its affiliates, and JetBrains Marketplace are not parties to this EULA. The Developer, not JetBrains, licenses the Plugin to You.

## 1. Plugin Purpose

AI Review and Commit is a JetBrains IDE plugin that helps developers review selected Git changes before committing. The Plugin can generate AI-assisted review findings, commit readiness information, fix prompts, and commit message drafts from the changes selected in the IDE Commit panel.

The Plugin is not an AI model, AI chat service, hosted code review service, security scanner, or substitute for professional engineering review. It helps You send selected change context to AI services You configure and presents the returned result in the IDE.

## 2. License Grant

Subject to this EULA, the Developer grants You a limited, worldwide, non-exclusive, non-transferable, and non-sublicensable license to install and use the Plugin in JetBrains IDEs compatible with the Plugin.

You may use the Plugin only in accordance with this EULA, the Plugin documentation, the JetBrains Marketplace terms applicable to Your download or purchase, and the license or subscription confirmation provided through JetBrains Marketplace.

## 3. Free, Trial, and Pro Features

The Plugin may be distributed as a freemium plugin through JetBrains Marketplace.

Free functionality may include configuring backend profiles and previewing limited or masked AI review and commit message output.

Some functionality may require an active Pro license, subscription, or trial. Pro functionality may include full AI review results, complete commit messages, copyable fix prompts, diagnostics, and other productivity features.

The exact free limits, Pro limits, subscription terms, and trial availability are shown in the Plugin, JetBrains Marketplace, or Your purchase or trial confirmation. We may change feature boundaries for future Plugin versions, but such changes will not affect rights already granted to You for a paid subscription period except as permitted by applicable law and JetBrains Marketplace policies.

If a free trial is offered through JetBrains Marketplace, the trial is governed by JetBrains Marketplace licensing and trial mechanisms. After the trial expires, Pro features require an active subscription or other valid entitlement.

## 4. Subscription and Payment

If You purchase a paid subscription, Your right to use Pro features is limited to the subscription period and license scope confirmed by JetBrains Marketplace.

Payments, taxes, billing, renewals, cancellations, and refunds are handled through JetBrains Marketplace or its authorized payment providers, subject to the applicable JetBrains Marketplace terms and policies.

The Developer does not receive or store Your payment card details.

## 5. AI Backend Profiles and API Keys

The Plugin is designed to work with AI backend profiles configured by You, including API keys, endpoints, providers, and model names. API keys are stored using JetBrains PasswordSafe or other IDE-provided secure storage mechanisms where available.

When You run AI review or commit message generation, the Plugin may send selected Git diff content, relevant project context, IDE signals, model prompts, and metadata such as relative file paths or line ranges to the AI endpoint configured in the active backend profile.

You are responsible for selecting an appropriate AI provider, endpoint, model, account, API key, and data-sharing policy for Your project. Your use of any third-party AI provider is governed by that provider's terms, privacy policy, security policy, and billing terms.

The Developer does not operate a hosted AI backend for the Plugin unless separately stated in future documentation or service terms. In the current BYOK/API-key workflow, requests are sent from Your IDE to the endpoint You configure.

## 6. Restrictions

You may not:

- reverse engineer, decompile, disassemble, or otherwise attempt to derive the source code of the Plugin, except where such restriction is prohibited by applicable law;
- modify, adapt, translate, or create derivative works based on the Plugin without prior written permission from the Developer;
- sublicense, rent, lease, sell, resell, distribute, or otherwise transfer the Plugin or Your license rights to another party;
- use the Plugin to violate applicable law, third-party rights, trade secret obligations, confidentiality obligations, or JetBrains Marketplace policies;
- bypass, disable, or interfere with licensing, subscription, trial, or feature-limit mechanisms;
- use the Plugin in a way that could damage, disable, overburden, or impair JetBrains IDEs, JetBrains Marketplace, AI providers, or related services.

## 7. Ownership

The Plugin is licensed, not sold. The Developer and its licensors retain all rights, title, and interest in and to the Plugin, including all intellectual property rights.

This EULA does not grant You any rights to the Developer's trademarks, logos, product names, or branding except as necessary to identify the Plugin.

## 8. User Content and Project Code

You retain ownership of Your code, files, prompts, review results, commit messages, and project content.

The Plugin is designed to operate inside Your JetBrains IDE. It may read selected Git changes and relevant project files in order to prepare AI prompts and review context. The Plugin does not, by itself, transfer Your project code to the Developer's servers.

If You run AI review or commit message generation, You instruct the Plugin to send the selected change context to the AI endpoint configured by You. You are responsible for ensuring that You have the right to send that content to the selected AI provider, including any confidential, proprietary, personal, regulated, or third-party code.

The Plugin may place generated fix prompts, diagnostics, review output, or commit messages on Your system clipboard when You choose to copy them. If You paste or send that content to external tools, websites, internal assistants, chat applications, repositories, or other third-party services, You are responsible for that action and for complying with the terms and privacy policies of those services.

License checks, paid feature activation, subscriptions, and trials may rely on JetBrains IDE and JetBrains Marketplace licensing mechanisms.

## 9. Privacy

The Plugin is intended to minimize data collection by the Developer. In the current BYOK/API-key workflow, the Developer does not intentionally collect or store Your source code, API keys, prompts, review results, commit messages, or project files.

Any data processed by JetBrains IDEs or JetBrains Marketplace, including license verification, marketplace accounts, downloads, payments, and crash or usage reporting controlled by JetBrains products, is subject to JetBrains' applicable terms and privacy policies.

Any data sent to AI providers through the endpoints You configure is subject to those providers' applicable terms and privacy policies.

If a separate Privacy Policy is published for the Plugin, that Privacy Policy will provide additional details and will be incorporated by reference into this EULA where applicable.

## 10. AI Output and Development Decisions

AI-generated review findings, scores, fix prompts, and commit messages may be incomplete, inaccurate, misleading, unsafe, or inappropriate for Your project.

You are solely responsible for reviewing, validating, editing, accepting, rejecting, or acting on any AI-generated output. The Plugin does not guarantee that it will find all bugs, security issues, regressions, compliance issues, style problems, or release blockers.

You should not rely on the Plugin as the only review, testing, security, compliance, or release approval mechanism for critical code.

## 11. Updates and Support

The Developer may provide updates, bug fixes, compatibility changes, or new versions of the Plugin at its discretion.

The Developer may modify, add, or remove features in future versions, including free and Pro feature boundaries, as long as such changes comply with applicable law and JetBrains Marketplace policies.

Support may be provided through the contact information, issue tracker, or documentation links published on JetBrains Marketplace or in the Plugin documentation. The Developer does not guarantee any particular response time or availability of support.

## 12. Third-Party Software and Services

The Plugin runs inside JetBrains IDEs and may interoperate with JetBrains Platform APIs, Git, and user-configured AI providers or API-compatible gateways.

Claude, Codex, OpenAI, Anthropic, DeepSeek, and any other AI providers or API-compatible services are not provided by the Developer unless expressly stated in separate service terms.

Your use of third-party software or services is governed by the terms and policies of those third parties.

## 13. Disclaimer of Warranty

To the maximum extent permitted by applicable law, the Plugin is provided "as is" and "as available", without warranties of any kind.

The Developer disclaims all express, implied, statutory, and other warranties, including warranties of merchantability, fitness for a particular purpose, title, non-infringement, accuracy, reliability, availability, and error-free operation.

The Developer does not warrant that the Plugin will meet Your requirements, operate without interruption, be compatible with every IDE version, AI provider, API gateway, model, project type, or workflow, produce correct review findings or commit messages, or be free from defects, security issues, or harmful components.

## 14. Limitation of Liability

To the maximum extent permitted by applicable law, the Developer will not be liable for indirect, incidental, special, consequential, exemplary, or punitive damages, or for lost profits, lost revenue, lost data, lost code, business interruption, loss of goodwill, security incidents, release failures, or cost of substitute services, arising out of or related to the Plugin, AI provider usage, AI-generated output, or this EULA.

To the maximum extent permitted by applicable law, the Developer's total aggregate liability arising out of or related to this EULA or the Plugin will not exceed the amount You paid for the Plugin through JetBrains Marketplace during the three months immediately preceding the event giving rise to the claim.

JetBrains, its affiliates, and JetBrains Marketplace are not parties to this EULA and are not responsible or liable to You under this EULA.

Some jurisdictions do not allow certain limitations of liability, so some limitations may not apply to You.

## 15. Termination

This EULA remains in effect until terminated.

Your rights under this EULA will terminate automatically if You violate this EULA, if Your subscription expires or is cancelled with respect to Pro features, or if You no longer have a valid entitlement for paid functionality.

Upon termination, You must stop using the Plugin features for which You no longer have valid rights and uninstall the Plugin if required.

Sections concerning ownership, restrictions, user content, privacy, AI output, disclaimers, limitation of liability, termination effects, and general terms will survive termination.

## 16. Changes to This EULA

The Developer may update this EULA from time to time. Updated terms may be published through JetBrains Marketplace, the Plugin documentation, or another reasonable channel.

If You continue to use the Plugin after the updated EULA becomes effective, You agree to the updated EULA. If You do not agree, You must stop using the Plugin.

## 17. Governing Law

Unless applicable law requires otherwise, this EULA will be governed by the laws applicable to the Developer's place of residence or business, excluding conflict-of-law rules.

Nothing in this EULA limits any mandatory rights You may have under applicable consumer protection or other mandatory laws.

## 18. Contact

For questions about this EULA or the Plugin, contact:

Developer/Vendor: 甲木庚金  
Email: 15620954631@163.com
