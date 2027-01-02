<!-- https://www.kimi.ai/help/kimi-api/api-data-security -->
Download
DownloadTry Kimi
20 results found
- Kimi API overview
Kimi API overview
Kimi API Open Platform provides developers with powerful large language model capabilities, helping you
Kimi API overview > Main concepts > Text and multimodal models
kimi-k3.1-pro is Kimi's flagship 3T-class model with a 1M-token context window, built for long-horizon coding and end-to-end knowledge work with native visual understanding. For faster output, choose the high-speed variant kimi-k3.1-pro-highspeed. The input to a model is commonly called a "prompt", and clear instructions plus
Kimi API overview > Quick start
Visit platform.kimi.ai to register a developer account.
Create an API key in the console.
Complete your first API call by following the Quickstart.
Choose the right model and parameters based on your business needs
- API troubleshooting
API troubleshooting > Are balances and API keys shared between the Kimi API Open
No. The Kimi API Open Platform, Kimi Code, and Kimi Membership are independent products. Their billing models, balances/benefits, and API keys are not interchangeable:
The Kimi API Open Platform is pay-as-you-go with no subscription plan. To call the Kimi API, create an API key in the Open Platform console and use the endpoint for your region — see
API troubleshooting > What is the output length of the Kimi model?
kimi-k3.1-pro and kimi-k3 support a 1M-token context window, and max_completion_tokens defaults to 131072. The available output
API troubleshooting > Why are API results different from Kimi Assistant results?
The Kimi API and Kimi Assistant are different product experiences. The model version, system prompt, context management, tool configuration, and product policies may differ, so identical input does not necessarily produce identical output.
When using the API, choose a model, set the system prompt, manage conversation context, and declare the required tools
- Kimi Code Overview
…Endpoint Examples
OpenAI Compatible
(Chat Completions and Responses protocols) China: https://api.kimi.com/coding/v1
Overseas: https://api.kimi.ai/coding/v1 https://api.kimi.ai/coding/v1/chat/completions
https://api.kimi.ai/coding/v1/responses
Anthropic Compatible China: https://api.kimi.com/coding/
Overseas: https://api.kimi.ai/coding/ https://api.kimi.ai/coding/v1/messages
…team collaboration and usage management, please visit the Kimi Platform.
Comparison Item Kimi Code Platform Kimi Platform
Base URL OpenAI Compatible:
China https://api.kimi.com/coding/v1
Overseas https://api.kimi.ai/coding/v1
Anthropic Compatible:
China https://api.kimi.com/coding/
Overseas https://api.kimi.ai/coding/ China https://api.moonshot.cn/v1
Overseas https://api.moonshot.ai/v1
Billing Membership subscription, monthly
Kimi Code Overview > Getting Started > Using the Official Client > Kimi Code for
For developers who prefer the VS Code editor. Collaborate with AI in the editor sidebar, supporting code completion, file editing, web search, and automated tasks.
Search for "Kimi Code" in the VS Code Extensions marketplace to install, or visit Visual Studio Marketplace. After installation, complete the connection via the login button in the sidebar — no need to manually manage an API Key.
If the extension doesn't appear after installation, restart VS Code or run "Developer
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
…or later:
node --version
npm install -g @moonshot-ai/kimi-code
pnpm add -g @moonshot-ai/kimi-code
If you previously installed the Python version, run kimi --version first. If it still shows the legacy version, reports that it is unmaintained, or cannot be found, run this path check in your terminal (see kimi doctor):
hash -r && node "$(npm root -g)/@moonshot-ai/kimi-code/dist/main.mjs" doctor path --fix
"$(command -v kimi)" "$(command -v kimi-legacy)" && hash -r && kimi --version
Kimi Code CLI · Getting started > Getting started > Common commands and keyboard
For a first-time user
- Kimi Business
…sales@moonshot.ai
20+ Place separate online orders Buy online sales@moonshot.ai
Large-scale API Tokens Buy API on the open platform Kimi API Platform Contact sales (fill out form)
…default
Up to 1M tokens of context for long conversations
Unlock all advanced features: Kimi Work / Swarm / Dashboard / Plugins
Kimi Code available
Dedicated technical support
Kimi Business
Kimi Business is an intelligent workspace solution designed for enterprise teams, providing complete AI capabilities while ensuring enterprise data security and supporting team collaboration.
Kimi Business offers annual subscriptions starting from 2 seats (up to 150 seats per purchase),
- FAQ
…connection issues: Confirm you can access the API service addresses (such as api.kimi.ai or api.moonshot.ai).
Note: Distinguish Platforms
Kimi Code membership benefits and the Kimi Platform have different Base URLs. Please ensure your Base URL and API Key are matched correctly.
Platform Base URL Billing Key Source
Kimi Code Anthropic-compatible: China https://api.kimi.com/coding/
Overseas https://api.kimi.ai/coding/ Membership subscription (quota included) Kimi Code Console
Kimi Open Platform China
…image_in capability.
Check clipboard content: Make sure the clipboard contains actual image data, not just a file path.
Visit the Kimi Membership page and follow the instructions to submit an invoice request or upgrade your plan.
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
Kimi Claw Android overview > Feedback and Help
If you encounter any problems or have suggestions during
Kimi Claw Android overview > Download and install > Download Kimi Claw Android
You can download it in the following ways:
- Kimi overview
Kimi overview
Kimi is an AI assistant developed by Moonshot AI, with built-in web search, deep thinking, multimodal reasoning, and ultra-long context conversations.
Visit kimi.ai or download the Kimi app to start chatting, creating, researching, and building. Developers can head to the Kimi Open Platform for APIs and tools to integrate Kimi's capabilities into their own applications.
Kimi overview > Interface guide > Web
Use Kimi directly in your browser at kimi.ai — no download required. Click "+" in the input box to upload files, enable Swarm or Goal
…Windows), or a spare Android phone, with ready-to-use skills and messaging app integrations kimi.ai/bot
Kimi Work A general-purpose local Agent for knowledge workers, built on Kimi Code and powered by models including K3.1 Pro, K3.2 Flash, and K3, providing local Agent basics (skills, scheduled tasks) plus the online Kimi Agent's website building and PPT, along with professional database plugins via the Plugin Center kimi.com/products/kimi-work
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
↑ / ↓ Browse input history in the input box
Type "Kimi Code" in the command palette to access more commands: open in new tab, open in sidebar, new conversation
Manually install Kimi Code CLI and configure kimi.executablePath in VS Code settings, or ensure the built-in CLI exists.
- API pricing
API pricing > Additional feature billing > Batch API
kimi-k3.1-pro and kimi-k3 support asynchronous Batch API inference for large-scale, latency-tolerant workloads at 60% of standard prices. See Batch Pricing and Use the Batch API.
API pricing > Billing basics
Per-token billing: each API call is billed separately for input tokens and output tokens.
Token unit: 1M = 1,000,000 tokens. For typical English text, 1 token is roughly 3–4 characters. Use the Token Estimation API to estimate input tokens before sending a request.
Multimodal input: images and videos use dynamic
API pricing > How are Kimi K3.1 Pro and the K3 series billed?
kimi-k3.1-pro, kimi-k3.1-pro-highspeed, and kimi-k3 all support a 1M-token context window and use flat pay-as-you-go pricing with no tiering by
- Kimi Claw Desktop overview
…Instant Thinking and ready-to-use skills, links your shared Membership Credits, and sets up Kimi Web Search for internet access. No API setup required.
Membership requirement — One-click deployment requires a Pro plan or above (legacy Allegretto or above plans remain eligible). See Pricing details.
Instance limit — Each account supports a maximum of 1 Kimi Claw Desktop at a time. If you switch machines and deploy on a new one, you will be prompted to unlink the previous instance first.
Membership expiry — If your membership expires, Kimi Claw Desktop will be paused. Your local data remains on your device, and you can resume after renewing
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
Kimi Claw Desktop overview > Step 1: Download the Kimi desktop app and upgrade
First, download the Kimi desktop app and sign in to your account.
System requirements
Item Requirement
Operating system macOS or Windows
Membership tier Pro or above (legacy Allegretto or above)
After downloading, sign in to your Kimi account and confirm your membership is at the Pro level or above (legacy Allegretto or above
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
Kimi Code Desktop · Quick Start > Quick Start > Choose a workspace > Open a
With Kimi Code CLI installed, you can launch Desktop and start a new session from the terminal. The command uses the current directory by default; pass a path to open a specific workspace:
Start a new session in the current directory
kimi app
Start a new session in a specific directory
kimi app /path/to/project
Kimi Code Desktop · Quick Start
Quick Start
This page covers getting started and basic operations. For more features and the latest changes, see the complete guide maintained by the Kimi Code team.
Kimi Code Desktop is the desktop client for Kimi Code. Open a local project in a graphical interface, ask the Agent to read and modify code through conversation, and check the results with the Changes view, File Preview, and the terminal.
The Kimi Code Desktop home: type a message to start a conversation.
- Contact and Feedback
…the CLI up to date? (run kimi --version, and update if needed)
Can you reach Kimi's service? A corporate network or proxy may block api.kimi.ai
Are you signed in, and is your API Key valid?
Are the current working directory and file permissions OK?
Search existing issues or open a new one in the Kimi Code CLI repository:
https://github.com/MoonshotAI/kimi-code/issues
Run /feedback in the Kimi Code CLI interactive UI, then choose what to upload alongside your report:
No attachment — text
- Business cooperation & sales
Business cooperation & sales
Kimi Open Platform offers a range of partnership options for enterprise clients to meet business needs
Are dedicated products and services available for business customers? > Kimi Bus
Kimi Assistant now offers Kimi Business membership benefits. Visit https://www.kimi.ai/membership/pricing to subscribe online.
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
If you have already added skills in Kimi Agent (web version), Kimi Claw can directly sync and display these skills without requiring reconfiguration.
When Kimi Claw detects that skill versions are inconsistent between the two platforms, it will display a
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
Kimi Claw overview > Product overview > Link an existing OpenClaw
If you've already self-hosted an OpenClaw instance, you can connect it to Kimi by installing the Kimi plugin:
Go to kimi.ai/bot and select Link existing OpenClaw.
Copy and run the provided command on your OpenClaw device to install the plugin, then click Done.
Once connected, you can chat with your OpenClaw through Kimi.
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
