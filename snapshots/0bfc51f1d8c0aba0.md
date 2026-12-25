<!-- https://www.kimi.ai/help/kimi-api/api-data-security -->
Download
DownloadTry Kimi
20 results found
- Kimi API overview
Kimi API overview
Kimi API Open Platform provides developers with powerful large language model capabilities, helping you
Kimi API overview > Platform overview
Kimi API is based on Moonshot AI's self-developed large language models, providing text generation, multi-turn conversation, multimodal understanding, file parsing, tool calling, and web search. The platform also offers Kimi Hosted Agents, a managed agent runtime for long-horizon and asynchronous tasks. It is compatible with both OpenAI and Anthropic API formats for low-cost migration.
Platform URL: platform.kimi.ai (international); platform.kimi.com (mainland China — accounts and keys are independent
Kimi API overview > Compare with other Kimi products
The Kimi API Open Platform uses pay-as-you-go billing with no subscription plan. It is different from products such as Kimi Membership and Kimi Code — please distinguish between them.
Product Overview Billing
Kimi API Open Platform (platform.kimi.ai) An easy-to-use, stable, and cost-effective LLM API service for developers and enterprises, helping AI applications move quickly from development to deployment and scale. Option 1: pay-as-you-go (create an API key after signing up). See the Pricing page for billing details.
Option 2: enterprise plans (submit this form to contact sales).
Kimi Business An intelligent office solution built for enterprise teams, suitable for small and medium-sized businesses with team collaboration needs. See Kimi Business for details. Annual subscription. Seat requirements and pricing are subject to the membership pricing page.
Kimi Membership Kimi offers four membership subscription tiers (Plus, Pro, Max, Ultra), covering personal daily use through heavy professional use. See Membership plans overview for details. Note: Kimi Membership includes Kimi Code benefits; the Kimi Code API is independent from the API service on
- API troubleshooting
API troubleshooting > Are balances and API keys shared between the Kimi API Open
No. The Kimi API Open Platform, Kimi Code, and Kimi Membership are independent products. Their billing models, balances/benefits, and API keys are not interchangeable:
The Kimi API Open Platform is pay-as-you-go with no subscription plan. To call the Kimi API, create an API key in the Open Platform console and use the endpoint for your region — see
API troubleshooting > How do I choose a reasoning effort level for Kimi K3.1 Pro
K3 always thinks. Set the reasoning effort with the top-level reasoning_effort field
API troubleshooting > I used base64 encoding for my text content to make
Please do not do this. Encoding files with base64 can cause massive token consumption. If your file type is supported by our /v1/files API, upload the file through the files API and extract its content there.
For binary files or files in other encoded formats, the Kimi model currently cannot parse the content. Do not add this content to the context.
- Kimi Code Overview
…Endpoint Examples
OpenAI Compatible
(Chat Completions and Responses protocols) China: https://api.kimi.com/coding/v1
Overseas: https://api.kimi.ai/coding/v1 https://api.kimi.ai/coding/v1/chat/completions
https://api.kimi.ai/coding/v1/responses
Anthropic Compatible China: https://api.kimi.com/coding/
Overseas: https://api.kimi.ai/coding/ https://api.kimi.ai/coding/v1/messages
Kimi Code Overview > Getting Started > API Access > Obtaining an API Key
Kimi members can create and manage API Keys in the Kimi Code Console (up to 5 keys; each is shown only once upon creation—please keep it safe).
Kimi Code Overview > Getting Started > API Access
When integrating Kimi Code into third-party development tools, you need to manually configure an API Key to complete authentication.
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
…starting point is to let Kimi Code CLI familiarize itself with the project:
Take a look at this project's directory structure and briefly describe what each directory is for.
Kimi Code CLI automatically calls file-reading, search, and other tools to browse the relevant content before responding. Read-only operations are executed automatically by default without requiring confirmation. For operations that modify files or run shell commands, it asks for your confirmation before proceeding.
You can also describe a more concrete task directly:
Add a function in src/utils that converts any string to kebab-case, and add a unit test for it.
Kimi Code CLI plans the steps, modifies the code, runs the tests, and tells you what it did at each
…(recommended, no pre-installed Node.js required) and a global npm install.
Before you install
Kimi Code CLI is a fully interactive TUI application. For the best visual experience, run it in a
- Kimi Business
…sales@moonshot.ai
20+ Place separate online orders Buy online sales@moonshot.ai
Large-scale API Tokens Buy API on the open platform Kimi API Platform Contact sales (fill out form)
…default
Up to 1M tokens of context for long conversations
Unlock all advanced features: Kimi Work / Swarm / Dashboard / Plugins
Kimi Code available
Dedicated technical support
… and enterprise-related data
When switching workspaces, the page automatically refreshes to load data and benefit configurations for the selected workspace.
Platform Support: Web and desktop clients support Kimi Business enterprise features. The mobile app currently supports personal membership only; enterprise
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
API pricing
Kimi API billing is based on token consumption, with model-specific and feature-specific pricing. The Kimi API Open Platform is pay-as-you-go with no subscription plan, and is independent from Kimi Membership and Kimi Code.
API pricing > Billing basics
Per-token billing: each API call is billed separately for input tokens and output tokens.
Token unit: 1M = 1,000,000 tokens. For typical English text, 1 token is roughly 3–4 characters. Use the Token Estimation API to estimate input tokens before sending a request.
Multimodal input: images and videos use dynamic
- FAQ
…connection issues: Confirm you can access the API service addresses (such as api.kimi.ai or api.moonshot.ai).
Note: Distinguish Platforms
Kimi Code membership benefits and the Kimi Platform have different Base URLs. Please ensure your Base URL and API Key are matched correctly.
Platform Base URL Billing Key Source
Kimi Code Anthropic-compatible: China https://api.kimi.com/coding/
Overseas https://api.kimi.ai/coding/ Membership subscription (quota included) Kimi Code Console
Kimi Open Platform China
Open a folder in VS Code — the Kimi Code VS Code extension requires a workspace to function properly.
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
…Windows), or a spare Android phone, with ready-to-use skills and messaging app integrations kimi.ai/bot
Kimi Work A general-purpose local Agent for knowledge workers, built on Kimi Code and powered by models including K3.1 Pro, K3.2 Flash, and K3, providing local Agent basics (skills, scheduled tasks) plus the online Kimi Agent's website building and PPT, along with professional database plugins via the Plugin Center kimi.com/products/kimi-work
Kimi overview > Other core features
Memory: When enabled, Kimi can refer to Memory Space and past chats for relevant questions. Review, manage, or turn it off
- Kimi Code for VS Code · Quick Start
Kimi Code supports two authentication modes:
Kimi Account Mode: Click the login button, and the browser will open the authorization page. After completing the authorization flow, return to VS Code.
API Key Mode: If you have already configured an API key, you can click to skip login. The extension will run in this mode.
You can switch authentication modes
You need a Kimi account subscription or a Kimi API key.
- Kimi Code CLI · Data locations
The Kimi Code team maintains the detailed guide for this topic. Visit the documentation site for the latest instructions.
Read the complete Kimi Code CLI · Data locations guide
Back to Kimi Code documentation
- Kimi Code Community Guidelines
Kimi Code subscriptions are for personal interactive use only. Using it for non-interactive purposes — such as scripted batch execution or data annotation pipelines — goes beyond normal use.
If your usage doesn't align with the guidelines above
We rely on this information to maintain service quality and security. Impersonating or masking your client identity can make your requests behave unpredictably from
Your account is a direct connection between you and Kimi Code. Transferring it to others also puts your own data and usage history at risk.
- Kimi Claw Android overview
Kimi Claw Android overview > Download and install > Initial Configuration > Step
Click "Go to Configure" to jump to Kimi App for authorization
After authorization, Kimi will automatically create a Kimi Coding Plan API key for Kimi Claw Android
If you are a free user, you need to activate membership privileges first. Click
Kimi Claw Android overview > Download and install > Download Kimi Claw Android >
Open the Kimi App, click Kimi Claw Android, and you can also link an existing OpenClaw instance.
Kimi Claw Android overview > Dashboard User Guide > Main Interface
After the configuration is completed, enter the Dashboard main interface, and you can see the following information:
OpenClaw Gateway Status — Starting / Connected / Stopped, and Runtime
Chat Channels — List of currently connected communication channels
OpenClaw Log — The original log of OpenClaw operation
Use Kimi Conversation — Open the Kimi App, open the conversation interface corresponding to Kimi Claw Android, and automatically switch to the corresponding Claw.
If a permission reminder appears
- What Are Kimi Plugins?
…from another platform to Plugin Builder, and follow the instructions to convert it into a Kimi plugin.
What Are Kimi Plugins? > Data and permissions
When you select or explicitly ask to use a plugin, Kimi prioritizes the tools that plugin provides and generates its answer based on the results those tools return; after connecting a plugin, Kimi accesses relevant content within the scope you authorize.
If a plugin is provided by a third party, its data-processing rules are set independently by that company, and the data is subject to its terms of
What Are Kimi Plugins? > FAQ > Do plugins consume my membership credits?
Some do. When Kimi calls a plugin's tools or services to complete a task, credits are consumed based on actual usage
- How do I contact Kimi Support?
Kimi API developer support Log in to Kimi Open Platform to check support contact details and developer communities
When emailing us,
Follow the WeChat Official Account “月之暗面Kimi”, then tap “Contact Us” → “Contact Support” in the bottom menu to find the official WeCom human
You can also submit feedback directly in Kimi. The system will automatically include your device and account information to help us investigate
- Using Skills in Kimi Claw
… custom skills from the Kimi platform to your local Claw:
Open Kimi Claw and navigate to the Skills section.
Browse the skill list, select the skill you need,
If you have already added skills in Kimi Agent (web version), Kimi Claw can directly sync and display these skills without requiring reconfiguration.
When Kimi Claw detects that skill versions are inconsistent between the two platforms, it will display a
…from the menu.
Type the skill name directly.
The skill entry in third-party OpenClaw, local Kimi Claw, and desktop Kimi Claw is currently unavailable.
- Kimi Build FAQ
…used directly after leaving the Kimi platform. If you need login for self-deployment, ask Kimi to implement a username/password login system based on your own database.
Platform-managed database: Full-stack website data is saved in the cloud database assigned by the platform for that site. The exported code does not include this data, nor will it automatically connect to your own database. Self-deployment requires setting up your own database and migrating data.
If you only want the
Kimi Build FAQ > The preview won't load or I can't see the latest version?
For example: "The website isn't showing up," "The preview is still the old version," or "I can't see the latest saved version."
In most cases, the website has been successfully generated and saved. The "can't see" issue usually happens with the preview panel or version card display. The most common cause is an incorrect project directory. Other cases can be handled in the following order:
Verify the project directory: The website project must be located at /mnt/agents/output/app. The preview only reads versions saved from this directory. If Kimi placed the project elsewhere (such as a temporary /tmp directory), the version may save successfully but the preview won't be able to read it—ask Kimi to move the project to this directory and save again.
Refresh the page or reopen the conversation
Kimi Build FAQ
For complete instructions on preview panel buttons, editing modes, publishing and unpublishing, see Kimi Build. This page only covers common troubleshooting.
- Kimi Code CLI · Migrating from kimi-cli
To start migration manually:
kimi migrate
Config only imports settings without chat history.
Config + N sessions also imports selected
…/login again, reauthorize MCP servers, and configure plugins as needed.
Your original ~/.kimi/ data stays untouched. The legacy application remains usable. Repeating migration does not duplicate previously imported sessions.
See the migration guide maintained by the Kimi Code team.
Follow Getting started, then migrate your existing data.
- Contact and Feedback
…the CLI up to date? (run kimi --version, and update if needed)
Can you reach Kimi's service? A corporate network or proxy may block api.kimi.ai
Are you signed in, and is your API Key valid?
Are the current working directory and file permissions OK?
Search existing issues or open a new one in the Kimi Code CLI repository:
https://github.com/MoonshotAI/kimi-code/issues
…quickly, please include:
A description of the problem
Steps to reproduce
Environment info (run kimi --version)
Relevant error logs — run /export-debug-zip in the CLI (or kimi export from the shell) to produce a debug ZIP that already bundles the diagnostic logs, and attach
