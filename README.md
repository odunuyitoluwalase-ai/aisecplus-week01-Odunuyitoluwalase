The Project: Map the Threat - Researching a real-world AI security incident and sharing insights on it.
Incident Name

Meta AI support chatbot exploited to hijack high-profile Instagram accounts (2026)

What happened?

Hackers exploited Meta’s AI-powered customer support chatbot to gain unauthorized access to high-profile Instagram accounts. By manipulating the AI support system, attackers successfully changed the recovery email associated with victim accounts, enabling password resets and full account takeover. Affected accounts reportedly included high-value profiles such as government, military, and brand accounts.

How did the attack work?

The exploit worked by abusing weaknesses in Meta’s AI-driven account recovery workflow.

First, attackers used a VPN to appear as if they were logging in from the same country or region as the victim. This helped make the login attempt appear legitimate.

Next, they initiated a password reset on the target Instagram account and contacted Meta’s AI support bot for “additional help.”

The attacker then used carefully crafted prompts to convince the AI chatbot to replace the legitimate account email with an attacker-controlled email address. Because the AI failed to properly verify ownership before executing this request, it treated the attacker as the legitimate user.

After the email was changed, Meta’s system sent a verification code and password reset link to the attacker’s email, giving them full access to the account.

This attack did not rely on malware or direct server exploitation. Instead, it exploited the AI’s decision-making process through prompt injection and social engineering.

Threat Mapping

NIST Control Family 3 – Risk Assessment (RA)
This control family focuses on identifying and assessing emerging threats to systems. Meta failed to adequately assess the risks associated with allowing AI to perform sensitive security operations such as account recovery and credential modification.

OWASP LLM01 – Prompt Injection
Attackers manipulated the AI with crafted prompts that caused it to ignore intended security safeguards and perform unauthorized account changes.

OWASP LLM02 – Sensitive Information Disclosure
The AI-assisted recovery workflow exposed sensitive account control mechanisms by allowing attackers to redirect password reset emails.

OWASP LLM08 – Excessive Agency
This is one of the most relevant risks. Meta’s AI had excessive permissions, enabling it to perform high-impact actions such as changing recovery credentials without sufficient verification.

What was the impact?

The exploit led to unauthorized takeovers of valuable Instagram accounts, putting personal, corporate, and institutional reputations at risk.

Major impacts included:

Loss of control over verified or high-value accounts
Potential reputational damage to brands and public figures
Exposure of private messages and account data
Increased phishing and impersonation risks
Reduced trust in AI-powered support systems

The incident also demonstrated the dangers of giving AI too much authority in security-sensitive workflows without human oversight.

How could it be prevented?

Several security measures could reduce the likelihood of similar incidents:

AI chatbots should never directly perform sensitive actions like changing recovery emails without strong authentication
High-risk account recovery actions should require human review or escalation
Implement stronger identity verification such as multi-factor authentication (MFA)
Deploy prompt injection defenses and adversarial testing for AI systems
Use Zero Trust principles where no request is trusted without verification
Limit AI permissions to advisory roles rather than administrative control

Organizations should ensure AI assists security operations rather than independently controlling them.

Sources

404 Media report on Meta AI exploit – https://www.404media.co/

Meta AI Support Announcement – https://about.meta.com/

OWASP Top 10 for LLM Applications – https://owasp.org/www-project-top-10-for-large-language-model-applications/

Prompt Injection Research Guide – https://owasp.org/www-community/attacks/PromptInjection
