<!-- https://www.kimi.ai/help/kimi-api/api-data-security -->
Download
DownloadTry Kimi
20 results found
- Kimi API overview
Kimi API overview
Kimi API Open Platform provides developers with powerful large language model capabilities, helping you
Kimi API overview > Main concepts > Language model inference service
The language model inference service is an API service based on the pretrained models developed and trained by Moonshot AI. Today, the platform offers Chat Completions, Responses, and Messages (Anthropic-compatible) APIs for conversation, code generation, visual understanding, and agent tasks. Models do not directly access
Kimi API overview > Getting an API key
You need an API key to use our service. You can create an API key in our Console.
- API troubleshooting
API troubleshooting > Are balances and API keys shared between the Kimi API Open
No. The Kimi API Open Platform, Kimi Code, and Kimi Membership are independent products. Their billing models, balances/benefits, and API keys are not interchangeable:
The Kimi API Open Platform is pay-as-you-go with no subscription plan. To call the Kimi API, create an API key in the Open Platform console and use the endpoint for your region — see
API troubleshooting > Error: model_not_found
Make sure your SDK is configured with base_url=https://api.moonshot.ai/v1. The model_not_found error is usually caused by using the OpenAI SDK without setting
API troubleshooting > The TPM or RPM limit in the error message does not match
If you encounter a rate_limit_reached_error while using the Kimi API, for example:
rate_limit_reached_error: Your account {uid}<{ak-id}> request reached TPM rate limit, current:{current_tpm}, limit:{max_tpm}
but the TPM or RPM limit in the error message does not match the TPM or RPM shown in the dashboard, first check whether you are using the correct api_key for the current account. In most cases, this mismatch is caused by using the wrong api
- Kimi Code Overview
…Endpoint Examples
OpenAI Compatible
(Chat Completions and Responses protocols) China: https://api.kimi.com/coding/v1
Overseas: https://api.kimi.ai/coding/v1 https://api.kimi.ai/coding/v1/chat/completions
https://api.kimi.ai/coding/v1/responses
Anthropic Compatible China: https://api.kimi.com/coding/
Overseas: https://api.kimi.ai/coding/ https://api.kimi.ai/coding/v1/messages
…Windows, and Linux.
Kimi Code Desktop macOS · Apple Silicon
Kimi Code Desktop macOS · Intel
Kimi Code Desktop Windows
Kimi Code Desktop Linux · AppImage
Kimi Code Desktop Linux · DEB
Kimi Code Desktop Linux · RPM
After installing, open the app and sign in with your Kimi account as prompted—no API Key management needed. See Desktop Quick Start for more.
Kimi Code Overview > Getting Started > Using the Official Client
Choose the client that fits you and
- Kimi Code CLI · Getting started
…project directory and run kimi to start the interactive UI:
cd your-project
kimi
To run a single instruction without entering the interactive UI, use -p:
kimi -p "Take a look at this project's directory structure"
To resume the previous session, add -c:
kimi -c
On first launch you need to configure an API source. In the interactive UI, enter /login to begin the login flow:
/login
/login opens a platform selector supporting two options:
Kimi Code (OAuth) — device-code flow; open the link on any device, sign in, and enter the code to authorize
Kimi Platform API key — enter an API key from platform.kimi.com or platform.kimi.ai
To sign out, enter /logout to clear the current credentials.
Using other AI providers
Requires Node.js 22.19.0 or later:
node --version
npm install -g @moonshot-ai/kimi-code
pnpm add -g @moonshot-ai/kimi-code
curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash
irm https://code.kimi.com/kimi-code/install.ps1 | iex
On Windows, install Git for Windows before first launch. Kimi Code CLI uses the bundled Git Bash as its shell environment; if Git Bash is installed in a custom location, set KIMI_SHELL_PATH to the absolute path of bash.exe.
The script automatically downloads the latest release
- Kimi Business
…sales@moonshot.ai
20+ Place separate online orders Buy online sales@moonshot.ai
Large-scale API Tokens Buy API on the open platform Kimi API Platform Contact sales (fill out form)
Core Benefits > Enterprise Features
Data Privacy Protection: Enterprise data is not used for model training, ensuring business information security
Member Management: Administrators can invite and remove members, flexibly allocating seats
…default
Up to 1M tokens of context for long conversations
Unlock all advanced features: Kimi Work / Swarm / Dashboard / Plugins
Kimi Code available
Dedicated technical support
- Kimi Build Full-Stack Capabilities
…GitHub. Currently, only Kimi account login or database-based username/password login are supported
Complex server-side API integrations, such as connecting to external SaaS services
…interaction logic
Back-end database Automatically builds a back-end database, with support for persistent data reads/writes and visual management
User login Supports Kimi account login, and can also build an account-and-password login system through the database
Version management AI automatically commits versions and supports rolling back to any historical version
- API pricing
API pricing > Additional feature billing > Batch API
kimi-k3.1-pro and kimi-k3 support asynchronous Batch API inference for large-scale, latency-tolerant workloads at 60% of standard prices. See Batch Pricing and Use the Batch API.
API pricing > Additional feature billing > Web search and page fetching
Web search and page fetching are billed per successful call, independently of each other:
Standalone REST APIs: calls to /v1/tools/search, /v1/tools/search_pro, or /v1/tools/fetch incur one charge when the request succeeds and returns non-empty results or page content. Failed or empty responses are not charged.
Responses API web_search: one charge applies when the server actually executes a search (web_search_call in the output). No charge applies if the model does not trigger a search, and image search incurs no extra fee.
Formula API web-search: executing the official web-search tool through the Formula API incurs one charge per execution.
Model input and output tokens are still billed at the model
API pricing > Cost optimization tips
Set max_completion_tokens appropriately to avoid unnecessarily long outputs.
Keep prefixes stable and choose the right cache TTL (5m / 1h) to maximize Context Caching hits.
Match reasoning_effort to task complexity. If cost is a concern, you can use the kimi-k3.1-pro model.
Use the Batch API (60% of standard pricing) for large offline workloads.
Configure a project daily spending budget
- FAQ
…connection issues: Confirm you can access the API service addresses (such as api.kimi.ai or api.moonshot.ai).
Note: Distinguish Platforms
Kimi Code membership benefits and the Kimi Platform have different Base URLs. Please ensure your Base URL and API Key are matched correctly.
Platform Base URL Billing Key Source
Kimi Code Anthropic-compatible: China https://api.kimi.com/coding/
Overseas https://api.kimi.ai/coding/ Membership subscription (quota included) Kimi Code Console
Kimi Open Platform China
Manually install Kimi Code CLI and configure kimi.executablePath in VS Code settings, or ensure the built-in CLI exists.
…membership status. If your quota is exhausted or membership has expired, renew or upgrade at Kimi Code.
- Kimi Code CLI · Server API
Kimi Code CLI · Server API
Kimi Code CLI and Desktop include Kimi Agent Protocol (KAP), which lets other AI agents hand off sessions with Kimi Code, organize local session history, and collaborate as an Agent Team. The Kimi Code team maintains the guide on the documentation site.
Read the Using in Other Agents guide (KAP)
Back to Kimi Code documentation
- Kimi overview
Kimi overview
Kimi is an AI assistant developed by Moonshot AI, with built-in web search, deep thinking, multimodal reasoning, and ultra-long context conversations.
Visit kimi.ai or download the Kimi app to start chatting, creating, researching, and building. Developers can head to the Kimi Open Platform for APIs and tools to integrate Kimi's capabilities into their own applications.
Kimi overview > Other core features
Memory: When enabled, Kimi can refer to Memory Space and past chats for relevant questions. Review, manage, or turn it off
…Windows), or a spare Android phone, with ready-to-use skills and messaging app integrations kimi.ai/bot
Kimi Work A general-purpose local Agent for knowledge workers, built on Kimi Code and powered by models including K3.1 Pro, K3.2 Flash, and K3, providing local Agent basics (skills, scheduled tasks) plus the online Kimi Agent's website building and PPT, along with professional database plugins via the Plugin Center kimi.com/products/kimi-work
- Kimi Code for VS Code · Quick Start
Kimi Code supports two authentication modes:
Kimi Account Mode: Click the login button, and the browser will open the authorization page. After completing the authorization flow, return to VS Code.
API Key Mode: If you have already configured an API key, you can click to skip login. The extension will run in this mode.
You can switch authentication modes
Open a folder in VS Code — the Kimi Code VS Code extension requires a workspace to function properly.
…guide maintained by the Kimi Code team.
Kimi Code for VS Code is an extension integrated into Visual Studio Code. After installation, you can
- Kimi Code CLI · Data locations
The Kimi Code team maintains the detailed guide for this topic. Visit the documentation site for the latest instructions.
Read the complete Kimi Code CLI · Data locations guide
Back to Kimi Code documentation
- Kimi Code Community Guidelines
Using Kimi Code to support your own work is completely fine. Repackaging it as a product to sell to others bypasses
If you'd like to connect with more like-minded Kimi Coders, join our Discord community and let's build together. Happy Coding!
Accessing Kimi through a forward proxy (like a VPN or company network) is fine. Sharing your account with others
- Kimi Claw Android overview
Kimi Claw Android overview > Download and install > Initial Configuration > Step
Click "Go to Configure" to jump to Kimi App for authorization
After authorization, Kimi will automatically create a Kimi Coding Plan API key for Kimi Claw Android
If you are a free user, you need to activate membership privileges first. Click
Kimi Claw Android overview > Frequently Asked Questions (FAQ) > Connectivity and
Check if the network connection
Kimi Claw Android overview > Automation > Typical Usage Scenarios > Travel and
Query taxi fares,
- What Are Kimi Plugins?
…from another platform to Plugin Builder, and follow the instructions to convert it into a Kimi plugin.
What Are Kimi Plugins? > Using plugins
After installing, type "/" in the input box or click + → Plugins, then select the plugin to invoke it; you can invoke multiple plugins at once.
You can also just describe what you need (for example, "look up this company on Tianyancha"), and Kimi will pick the right plugin automatically.
When Kimi calls a plugin's tools, it shows "Using the xx plugin" in its reply.
What Are Kimi Plugins? > Data and permissions
When you select or explicitly ask to use a plugin, Kimi prioritizes the tools that plugin provides and generates its answer based on the results those tools return; after connecting a plugin, Kimi accesses relevant content within the scope you authorize.
If a plugin is provided by a third party, its data-processing rules are set independently by that company, and the data is subject to its terms of
- How do I contact Kimi Support?
Kimi API developer support Log in to Kimi Open Platform to check support contact details and developer communities
When emailing us,
Join the official Kimi community:
Discord
X @Kimi_Moonshot
YouTube @KimiMoonshot
Kimi OpenPlatform Community
Reddit r/kimi
…you can also see Membership issue contact information. For media enquiries, please email pr@kimi.com.
- Using Skills in Kimi Claw
… custom skills from the Kimi platform to your local Claw:
Open Kimi Claw and navigate to the Skills section.
Browse the skill list, select the skill you need,
If you have already added skills in Kimi Agent (web version), Kimi Claw can directly sync and display these skills without requiring reconfiguration.
When Kimi Claw detects that skill versions are inconsistent between the two platforms, it will display a
Kimi Claw includes a built-in Clawhub Skill Library featuring verified, high-quality skills covering various common work scenarios:
Information Organization: News summaries, competitor comparisons, meeting minutes templates.
Analysis Work: Stock and industry review, data interpretation, risk identification.
Workflow Management: Complete processes from requirement breakdown
- Kimi Build FAQ
…used directly after leaving the Kimi platform. If you need login for self-deployment, ask Kimi to implement a username/password login system based on your own database.
Platform-managed database: Full-stack website data is saved in the cloud database assigned by the platform for that site. The exported code does not include this data, nor will it automatically connect to your own database. Self-deployment requires setting up your own database and migrating data.
If you only want the
Kimi Build FAQ > Can I download the website source code or export it to GitHub?
The current version supports
Emphasize in the website-building instruction that you want a full-stack webpage with a database and login functionality.
Alternatively, you can have the Agent generate the front-end page first
- Kimi Code CLI · Migrating from kimi-cli
To start migration manually:
kimi migrate
Config only imports settings without chat history.
Config + N sessions also imports selected
Follow Getting started, then migrate your existing data.
…/login again, reauthorize MCP servers, and configure plugins as needed.
Your original ~/.kimi/ data stays untouched. The legacy application remains usable. Repeating migration does not duplicate previously imported sessions.
See the migration guide maintained by the Kimi Code team.
- Contact and Feedback
…the CLI up to date? (run kimi --version, and update if needed)
Can you reach Kimi's service? A corporate network or proxy may block api.kimi.ai
Are you signed in, and is your API Key valid?
Are the current working directory and file permissions OK?
…quickly, please include:
A description of the problem
Steps to reproduce
Environment info (run kimi --version)
Relevant error logs — run /export-debug-zip in the CLI (or kimi export from the shell) to produce a debug ZIP that already bundles the diagnostic logs, and attach
Run /feedback in the Kimi Code CLI interactive UI, then choose what to upload alongside your report:
No attachment — text
