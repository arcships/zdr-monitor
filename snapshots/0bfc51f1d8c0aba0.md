<!-- https://www.kimi.ai/help/kimi-api/api-data-security -->
Download
DownloadTry Kimi
20 results found
- Kimi API overview
Kimi API overview
Kimi API Open Platform provides developers with powerful large language model capabilities, helping you
Kimi API overview > Main concepts > Text and multimodal models
kimi-k3.1-pro is Kimi's flagship 3T-class model with a 1M-token context window, built for long-horizon coding and end-to-end knowledge work with native visual understanding. For faster output, choose the high-speed variant kimi-k3.1-pro-highspeed. The input to a model is commonly called a "prompt", and clear instructions plus
Kimi API overview > Platform overview
Kimi API is based on Moonshot AI's self-developed large language models, providing text generation, multi-turn conversation, multimodal understanding, file parsing, tool calling, and web search. The platform also offers Kimi Hosted Agents, a managed agent runtime for long-horizon and asynchronous tasks. It is compatible with both OpenAI and Anthropic API formats for low-cost migration.
Platform URL: platform.kimi.ai (international); platform.kimi.com (mainland China — accounts and keys are independent
- API troubleshooting
API troubleshooting > Are balances and API keys shared between the Kimi API Open
No. The Kimi API Open Platform, Kimi Code, and Kimi Membership are independent products. Their billing models, balances/benefits, and API keys are not interchangeable:
The Kimi API Open Platform is pay-as-you-go with no subscription plan. To call the Kimi API, create an API key in the Open Platform console and use the endpoint for your region — see
API troubleshooting > What is the output length of the Kimi model?
kimi-k3.1-pro and kimi-k3 support a 1M-token context window, and max_completion_tokens defaults to 131072. The available output
API troubleshooting > How do I choose a reasoning effort level for Kimi K3.1 Pro
K3 always thinks. Set the reasoning effort with the top-level reasoning_effort field
- Kimi Code Overview
…Endpoint Examples
OpenAI Compatible
(Chat Completions and Responses protocols) China: https://api.kimi.com/coding/v1
Overseas: https://api.kimi.ai/coding/v1 https://api.kimi.ai/coding/v1/chat/completions
https://api.kimi.ai/coding/v1/responses
Anthropic Compatible China: https://api.kimi.com/coding/
Overseas: https://api.kimi.ai/coding/ https://api.kimi.ai/coding/v1/messages
Kimi Code Overview > Getting Started
Kimi Code allows members to use their benefits in both the official client and third-party platforms,
Kimi Code Overview > Getting Started > Using the Official Client
Choose the client that fits you and
- Kimi Code CLI · Getting started
…Move into your project directory and run kimi to start the interactive UI:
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
Kimi Code CLI · Getting started > Getting started > More operations
Interaction and basic operations. For upgrades, uninstalling, data locations, and troubleshooting, see the maintained guide.
Kimi Code CLI · Getting started > Getting started > Installation
Two installation options are available: the official install script (recommended, no pre-installed Node.js required) and a global npm install.
Before you install
Kimi Code CLI is a fully interactive TUI application. For the best visual experience, run it in a
- Kimi Business
…sales@moonshot.ai
20+ Place separate online orders Buy online sales@moonshot.ai
Large-scale API Tokens Buy API on the open platform Kimi API Platform Contact sales (fill out form)
…Expiration Rules
Member Removal: Removed members immediately lose enterprise workspace access and Kimi Business benefits; new benefits stop in next cycle
Subscription Expiration: All member benefits are
…default
Up to 1M tokens of context for long conversations
Unlock all advanced features: Kimi Work / Swarm / Dashboard / Plugins
Kimi Code available
Dedicated technical support
- FAQ
…connection issues: Confirm you can access the API service addresses (such as api.kimi.ai or api.moonshot.ai).
Note: Distinguish Platforms
Kimi Code membership benefits and the Kimi Platform have different Base URLs. Please ensure your Base URL and API Key are matched correctly.
Platform Base URL Billing Key Source
Kimi Code Anthropic-compatible: China https://api.kimi.com/coding/
Overseas https://api.kimi.ai/coding/ Membership subscription (quota included) Kimi Code Console
Kimi Open Platform China
Visit the Kimi Membership page and follow the instructions to submit an invoice request or upgrade your plan.
…image_in capability.
Check clipboard content: Make sure the clipboard contains actual image data, not just a file path.
- Kimi Build Full-Stack Capabilities
…GitHub. Currently, only Kimi account login or database-based username/password login are supported
Complex server-side API integrations, such as connecting to external SaaS services
…interaction logic
Back-end database Automatically builds a back-end database, with support for persistent data reads/writes and visual management
User login Supports Kimi account login, and can also build an account-and-password login system through the database
Version management AI automatically commits versions and supports rolling back to any historical version
- Kimi Claw Android overview
Kimi Claw Android overview > Download and install > Initial Configuration > Step
Click "Go to Configure" to jump to Kimi App for authorization
After authorization, Kimi will automatically create a Kimi Coding Plan API key for Kimi Claw Android
If you are a free user, you need to activate membership privileges first. Click
Kimi Claw Android overview > Frequently Asked Questions (FAQ) > Channels and
Please confirm that the Onboarding process has been fully completed (permission granting → installation of OpenClaw → configuration of Kimi account)
Check if the gateway status in the Dashboard is "Connected"
Try refreshing the Bot list in the Kimi App
Kimi Claw Android overview > Usage Tips > Use ClawHub Skills
Kimi Claw Android comes with ClawHub, a built-in skill library. You can manage and install skills in the settings to expand more capabilities for Claw.
Scenarios suitable for using Skills:
Information Organization: News Aggregation, Competing Product Comparison
Data Analysis: Market Review, Data Interpretation
Workflow Automation: A Complete Process from Requirement Decomposition to Output
- Kimi overview
Kimi overview
Kimi is an AI assistant developed by Moonshot AI, with built-in web search, deep thinking, multimodal reasoning, and ultra-long context conversations.
Visit kimi.ai or download the Kimi app to start chatting, creating, researching, and building. Developers can head to the Kimi Open Platform for APIs and tools to integrate Kimi's capabilities into their own applications.
Kimi overview > Interface guide > Mobile
Download the Kimi app for iOS, Android, or HarmonyOS.
Kimi overview > Chat and models
Kimi offers multiple models. Click the model selector in the lower-left corner of the input box to switch:
Model Highlights Best for
K3.1 Pro Latest flagship with 1M-token context and native vision; thinking always on (low / high / max) Complex coding, 3D creation, financial research, and professional work
K3.2 Flash First Flash model balancing speed, cost, and performance, with 1M-token context and native image/video input High-frequency everyday tasks and parallel subagent workflows
K3 Previous-generation flagship with 2.8T parameters, 1M-token context, and native vision Chat, knowledge work, and Agent tasks
K2.8 Preview Well-rounded and efficient, with performance close to K3 Everyday writing, summarization, and routine tasks
Instant Lightweight and fast Quick Q&A and casual chat
In the model selector, you can also adjust Thinking effort, Speed (High-Speed mode, Pro and higher), and Context length (Standard / Extra Long; Extra Long requires Max or higher, including legacy Allegro and higher). For large-scale search and batch processing, click the "+" menu in the lower-left corner of the input box and select Swarm (Search at scale and finish more in one run).
Web search runs automatically when Kimi decides it is needed. You can also manually turn it off or switch back to auto search under
- Kimi Code CLI · Server API
Kimi Code CLI · Server API
Kimi Code CLI and Desktop include Kimi Agent Protocol (KAP), which lets other AI agents hand off sessions with Kimi Code, organize local session history, and collaborate as an Agent Team. The Kimi Code team maintains the guide on the documentation site.
Read the Using in Other Agents guide (KAP)
Back to Kimi Code documentation
- Kimi Code for VS Code · Quick Start
Kimi Code supports two authentication modes:
Kimi Account Mode: Click the login button, and the browser will open the authorization page. After completing the authorization flow, return to VS Code.
API Key Mode: If you have already configured an API key, you can click to skip login. The extension will run in this mode.
You can switch authentication modes
Manually install Kimi Code CLI and configure kimi.executablePath in VS Code settings, or ensure the built-in CLI exists.
Open a folder in VS Code — the Kimi Code VS Code extension requires a workspace to function properly.
- API pricing
API pricing > Additional feature billing > Batch API
kimi-k3.1-pro and kimi-k3 support asynchronous Batch API inference for large-scale, latency-tolerant workloads at 60% of standard prices. See Batch Pricing and Use the Batch API.
API pricing > Cost optimization tips
Set max_completion_tokens appropriately to avoid unnecessarily long outputs.
Keep prefixes stable and choose the right cache TTL (5m / 1h) to maximize Context Caching hits.
Match reasoning_effort to task complexity. If cost is a concern, you can use the kimi-k3.1-pro model.
Use the Batch API (60% of standard pricing) for large offline workloads.
Configure a project daily spending budget
API pricing > Context caching
Automatic: the Kimi API automatically attempts to cache repeated request prefixes — no manual cache creation is required.
- Kimi Claw Desktop overview
…Instant Thinking and ready-to-use skills, links your shared Membership Credits, and sets up Kimi Web Search for internet access. No API setup required.
Membership requirement — One-click deployment requires a Pro plan or above (legacy Allegretto or above plans remain eligible). See Pricing details.
Instance limit — Each account supports a maximum of 1 Kimi Claw Desktop at a time. If you switch machines and deploy on a new one, you will be prompted to unlink the previous instance first.
Membership expiry — If your membership expires, Kimi Claw Desktop will be paused. Your local data remains on your device, and you can resume after renewing
Kimi Claw Desktop overview > Step 1: Download the Kimi desktop app and upgrade
First, download the Kimi desktop app and sign in to your account.
System requirements
Item Requirement
Operating system macOS or Windows
Membership tier Pro or above (legacy Allegretto or above)
After downloading, sign in to your Kimi account and confirm your membership is at the Pro level or above (legacy Allegretto or above
Kimi Claw Desktop overview > Step 2: Deploy locally
Go to the Kimi Claw page in the Kimi desktop app, click Deploy on my computer, and follow the on-screen steps to set up your Kimi Claw Desktop.
Each account supports a maximum of 1 Kimi Claw Desktop. If you previously deployed on another machine, you will be asked to confirm whether to disconnect that instance before continuing.
Migrate from an existing local OpenClaw
If you have another version of OpenClaw installed on the same machine, the system will ask whether you want to copy the following data:
Persona
Memory
Chat history
Workspace files
You can choose which data to migrate based on
- How do I contact Kimi Support?
Kimi API developer support Log in to Kimi Open Platform to check support contact details and developer communities
When emailing us,
Follow the WeChat Official Account “月之暗面Kimi”, then tap “Contact Us” → “Contact Support” in the bottom menu to find the official WeCom human
…you can also see Membership issue contact information. For media enquiries, please email pr@kimi.com.
- Kimi Code Desktop · Quick Start
Kimi Code Desktop · Quick Start > Quick Start > Sign in and connect a model >
To use another model provider:
Open Settings and go to the Model Providers area.
Add a provider and enter its API key, base URL, and model information.
Save the configuration, return to the session, and switch to the model in the Composer.
Send a read-only task to confirm that the model works.
Manual setup asks for a name, API protocol, API key, base URL, and model information.
For complete model and provider details, see Model Configuration
After signing in with your Kimi account, Desktop uses the official models available to your account. In the Composer model menu, you can search for models, pick from recently used models, and adjust reasoning effort in the thinking submenu, or view available models and model permissions in Settings.
Accounts without a Kimi membership cannot use the official models directly, and available models vary by membership plan
Kimi Code Desktop · Quick Start > Quick Start > Install and launch
System requirements: macOS 13.0
- Contact and Feedback
…the CLI up to date? (run kimi --version, and update if needed)
Can you reach Kimi's service? A corporate network or proxy may block api.kimi.ai
Are you signed in, and is your API Key valid?
Are the current working directory and file permissions OK?
Run /feedback in the Kimi Code CLI interactive UI, then choose what to upload alongside your report:
No attachment — text
…quickly, please include:
A description of the problem
Steps to reproduce
Environment info (run kimi --version)
Relevant error logs — run /export-debug-zip in the CLI (or kimi export from the shell) to produce a debug ZIP that already bundles the diagnostic logs, and attach
- Business cooperation & sales
Business cooperation & sales
Kimi Open Platform offers a range of partnership options for enterprise clients to meet business needs
Are dedicated products and services available for business customers? > Kimi API
The Kimi sales team can provide additional resources and support for business customers using the Kimi API. Please fill out the form at https://www.kimi.ai/contact-sales to contact sales.
Enterprise API service
Enterprise API service builds on the standard API offering with:
Higher rate limits and concurrency quotas
Dedicated technical support channel
- Using Skills in Kimi Claw
… custom skills from the Kimi platform to your local Claw:
Open Kimi Claw and navigate to the Skills section.
Browse the skill list, select the skill you need,
Kimi Claw includes a built-in Clawhub Skill Library featuring verified, high-quality skills covering various common work scenarios:
Information Organization: News summaries, competitor comparisons, meeting minutes templates.
Analysis Work: Stock and industry review, data interpretation, risk identification.
Workflow Management: Complete processes from requirement breakdown
…currently only supported on Kimi web platform.
We recommend completing some skill management operations (such as creating,
- Kimi Claw overview
Kimi Claw overview > Product overview > Choose where to deploy
Head to kimi.ai/bot and choose an option under Choose where to deploy:
On cloud server: Isolated data on a cloud server managed by Kimi, online 24/7 with no server purchase or command-line setup. Each account supports up to 1 cloud Kimi Claw instance.
On my computer: Deploy directly to your machine via the Kimi desktop app (macOS / Windows) to manage local files. See Kimi Claw Desktop overview.
On Android phone: Deploy OpenClaw to a spare Android device to automate mobile tasks. See the Kimi Claw Android guide.
Link existing OpenClaw: Already self-hosting OpenClaw? Install the Kimi plugin to connect it to Kimi.
One-click setup automatically configures the following for you:
Model and skills: Comes configured with Kimi Instant Thinking, ready-to-use skills, and Kimi Web Search.
Membership connection: Automatically links your Kimi membership benefits — no separate API key required.
…Claw overview > Product overview > Credits and service retention
Shared Membership Credits: Kimi Claw now uses your shared Membership Credits instead of separate Kimi Code credits, sharing the same monthly pool as other membership features.
Cloud running cost: A deployed cloud Kimi Claw retains its runtime environment and data, which deducts about 0.6% of your membership credits per day, settled at 4:00 PM. If you won
Kimi Claw overview
Product overview
Kimi Claw is an AI assistant with a unique personality and persistent long-term memory. Through Kimi Claw, you can deploy your own OpenClaw instance in the cloud, on your computer, or on a spare Android phone, and chat with it directly from Kimi or your favorite messaging apps.
- Contact us
You can also go to Kimi OpenPlatform Community
Best for:
API related questions
Technical issues while using Kimi API
Feature requests and feedback
You can also submit feedback directly inside Kimi:
Web: Click the Feedback button in the bottom-left corner, describe your issue, and submit.
Email: support@moonshot.ai
Best for:
Product feature questions
Technical issues while using Kimi
Account-related questions (non-billing)
Feature requests and feedback
