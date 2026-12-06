# Quick Usage Cases

Right to the point how-to

- [Quick Usage Cases](#quick-usage-cases)
  - [Case 0 : AIStack install and init](#case-0--aistack-install-and-init)
  - [Case 1 : Antigravity CLI](#case-1--antigravity-cli)
  - [Case 2 : Kilo Code VS Code extension + OpenAI](#case-2--kilo-code-vs-code-extension--openai)
  - [Case 3 : Kilo Code CLI + OpenAI](#case-3--kilo-code-cli--openai)
  - [Case 4 : Orla + OpenAI](#case-4--orla--openai)
  - [Case 5 : use Playwright CLI to take screenshot of a website](#case-5--use-playwright-cli-to-take-screenshot-of-a-website)
  - [Case 6 : OpenCode + OpenAI](#case-6--opencode--openai)
  - [Case 7 : OpenChamber desktop + OpenCode + OpenAI](#case-7--openchamber-desktop--opencode--openai)
  - [Case 7.5 : OpenChamber Server + OpenCode + OpenAI](#case-75--openchamber-server--opencode--openai)
  - [Case 8 : scan skills with NVIDIA skillspector + OpenAI](#case-8--scan-skills-with-nvidia-skillspector--openai)
  - [Case 9 : scan skills with Agent Skill Manager](#case-9--scan-skills-with-agent-skill-manager)
  - [Case 10 : scan skills with Cisco AI Skill Scanner + OpenAI](#case-10--scan-skills-with-cisco-ai-skill-scanner--openai)
  - [Case 11 : install the Rust runtime](#case-11--install-the-rust-runtime)
  - [Case 12 : configure Node.js internal runtime](#case-12--configure-nodejs-internal-runtime)
  - [Case 13 : install gemini-cli](#case-13--install-gemini-cli)
  - [Case 14 : gemini-cli and local MCP server](#case-14--gemini-cli-and-local-mcp-server)
  - [Case 15 : inventory AI tools with Geiger](#case-15--inventory-ai-tools-with-geiger)

## Case 0 : AIStack install and init

_"I want to use any how-to from case list, I MUST launch this once first"_

**_AIStack installation and initialization_** :
```
git clone https://github.com/StudioEtrange/aistack-cli.git
cd aistack-cli
./aistack init
```

## Case 1 : Antigravity CLI

_"I want to install Antigravity CLI from scratch and make it accessible from all my bash session"_

**_AIStack installation and initialisation_** :
```
git clone https://github.com/StudioEtrange/aistack-cli.git
cd aistack-cli
./aistack init
```

**_Antigravity CLI installation, register and launch_** :
```
./aistack agy install
./aistack agy info
./aistack agy register
```

**_in another shell session, launch_** :
```
agy
```

## Case 2 : Kilo Code VS Code extension + OpenAI

_"I want to install Kilo Code VS Code extension and using my OpenAI subscription with it."_

**_CPA installation and launch in background_** :

```bash
cd aistack-cli
./aistack cpa install
./aistack cpa up
./aistack cpa info
```

Use `./aistack cpa status` to check the CPA daemon, `./aistack cpa logs` to follow its logs, and `./aistack cpa down` to stop it.


**_Codex (OpenAI) login and model listing_** :
```bash
./aistack cpa login codex-oauth
./aistack cpa model list
```

**_Kilo Code installation_** :
```
./aistack kc install extension
```
**_Kilo Code connection_** :
```
./aistack kc connect cpa
```

To select an explicit default model and an optional small model:

```bash
./aistack kc connect cpa "gpt-6.1-sol" "gpt-6-luna"
```



## Case 3 : Kilo Code CLI + OpenAI

_"I want to install Kilo Code CLI and using my OpenAI subscription with it."_

**_CPA installation and launch in background_** :

```bash
cd aistack-cli
./aistack cpa install
./aistack cpa up
./aistack cpa info
```

Use `./aistack cpa status` to check the CPA daemon, `./aistack cpa logs` to follow its logs, and `./aistack cpa down` to stop it.


**_Codex (OpenAI) login and model listing_** :
```bash
./aistack cpa login codex-oauth
./aistack cpa model list
```

**_Kilo Code CLI installation_** :
```
./aistack kc install
```
**_Kilo Code connection_** :
```
./aistack kc connect cpa
```

To select an explicit default model and an optional small model:

```bash
./aistack kc connect cpa "gpt-6.1-sol" "gpt-6-luna"
```




## Case 4 : Orla + OpenAI

_"I want to install Orla agent and use it connected to my OpenAI subscription."_

**_CPA installation and launch in background_** :
```
cd aistack-cli
./aistack cpa install
./aistack cpa up
```
Use `./aistack cpa status` to check the CPA daemon, `./aistack cpa logs` to follow its logs, and `./aistack cpa down` to stop it.

**_Codex (OpenAI) login_** :
```
./aistack cpa login codex-oauth
./aistack cpa model list
```

**_orla installation_** :
```
./aistack orla install
```
**_orla connection_** :
```
./aistack orla connect agent cpa gpt-6-luna
```
**_orla agent test_** :
```
./aistack orla agent "Solve: If 2x + 3 = 7, what is x?"
```

## Case 5 : use Playwright CLI to take screenshot of a website

_"I want to install Playwright CLI, register for current shell and use it to take a screenshot of a website."_

```bash
cd aistack-cli
./aistack plw install
./aistack plw info
./aistack plw register
```

**_in another shell session, open webrowser and take a screenshot in current directory_** :

```bash
playwright-cli open https://github.com/StudioEtrange/aistack-cli --headed
playwright-cli screenshot
playwright-cli close
```

## Case 6 : OpenCode + OpenAI

_"I want to install OpenCode and using my OpenAI subscription with it."_

**_CPA installation and launch in background_** :
```bash
cd aistack-cli
./aistack cpa install
./aistack cpa up
```
Use `./aistack cpa status` to check the CPA daemon, `./aistack cpa logs` to follow its logs, and `./aistack cpa down` to stop it.

**_Codex (OpenAI) login and model listing_** :
```bash
./aistack cpa login codex-oauth
./aistack cpa model list
```

**_OpenCode installation and connection to CPA_** :

```bash
./aistack oc install
./aistack oc register

./aistack oc connect cpa
./aistack oc info
```

To select an explicit default model and an optional session-title model (`agents.title.model`, OpenCode 2):
```bash
./aistack oc connect cpa "gpt-6.1-sol" "gpt-6-luna"
```

**_in another shell session, launch_** :
```
opencode
```

## Case 7 : OpenChamber desktop + OpenCode + OpenAI

_"I want to use OpenChamber Desktop with my installed OpenCode from AIStack and using my OpenAI subscription."_ _(start with [Case 6 : OpenCode + OpenAI](#case-6--opencode--openai))_

```bash
./aistack och connect
```

## Case 7.5 : OpenChamber Server + OpenCode + OpenAI

_"I want to use OpenChamber in Web with my installed OpenCode from AIStack and using my OpenAI subscription."_ _(start with [Case 6 : OpenCode + OpenAI](#case-6--opencode--openai))_

**_OpenChamber server installation_** :

```bash
./aistack och install
./aistack och connect

./aistack och up --host 0.0.0.0 --port 3300
```

**_OpenChamber Web UI_** :

- Get password with `./aistack och info`
- Open a web browser to http://hostname:3300

**_OpenChamber Desktop connected to this server_** :

- Generate a link including credentials
```bash
./aistack och launch -- connect-url --server http://$(hostname):3300
```
- Open OpenChamber Desktop parameters, remote instances, import link

## Case 8 : scan skills with NVIDIA skillspector + OpenAI

_"I want to install NVIDIA skillspector and use it connected to my OpenAI subscription to scan skills."_

**_skillspector installation and launch_** :
```
./aistack sktor install
./aistack sktor register

./aistack sktor connect cpa gpt-6-luna
./aistack sktor launch
```

**_in another shell session, launch_** :
```
skillspector --help

cd $HOME
git clone https://github.com/anthropics/skills /tmp/skills

skillspector scan /tmp/skills/skills/algorithmic-art --no-llm --format markdown
skillspector scan /tmp/skills/skills/algorithmic-art --format markdown
skillspector scan /tmp/skills/skills/docx --no-llm  --format markdown
skillspector scan /tmp/skills/skills/docx --format markdown

rm -Rf /tmp/skills
```

## Case 9 : scan skills with Agent Skill Manager

_"I want to install Agent Skill Manager (asm) and use it to scan skills security and quality."_

**_asm installation and launch_** :
```
./aistack asm install
./aistack asm register

./aistack asm launch
```

**_in another shell session, launch_** :
```
asm --help
asm list
```

**_scan skill security_** :
```
asm audit security --json
asm audit security https://github.com/anthropics/skills/tree/main/skills/algorithmic-art
asm audit security https://github.com/anthropics/skills/tree/main/skills/algorithmic-art --json
asm audit security https://github.com/anthropics/skills/tree/main/skills/docx
```

**_scan skill quality_** :
```
git clone https://github.com/anthropics/skills /tmp/skills

asm eval /tmp/skills/skills/docx

rm -Rf /tmp/skills
```

## Case 10 : scan skills with Cisco AI Skill Scanner + OpenAI

_"I want to install Cisco AI Skill Scanner and use it connected to my OpenAI subscription to scan skills."_

**_CPA installation and launch in background_** :
```
cd aistack-cli
./aistack cpa install
./aistack cpa up
```
Use `./aistack cpa status` to check the CPA daemon, `./aistack cpa logs` to follow its logs, and `./aistack cpa down` to stop it.

**_Codex (OpenAI) login and model listing_** :
```
./aistack cpa login codex-oauth
./aistack cpa model list
```

**_Cisco AI Skill Scanner installation and connection_** :
```
./aistack ciss install
./aistack ciss register

./aistack ciss connect cpa "gpt-6-luna"
```

**_in another shell session, scan a skill_** :
```
skill-scanner --help

git clone https://github.com/anthropics/skills /tmp/skills

skill-scanner scan /tmp/skills/skills/algorithmic-art --use-behavioral
skill-scanner scan /tmp/skills/skills/algorithmic-art --use-behavioral --use-llm --format markdown

rm -Rf /tmp/skills
```

## Case 11 : install the Rust runtime

_"I want to use an isolated Rust toolchain without changing my system installation."_

```bash
cd aistack-cli
./aistack runtime add rust
./aistack rustc --version
./aistack cargo --version
```

Remove the managed Rust runtime with:

```bash
./aistack runtime remove rust
```

## Case 12 : configure Node.js internal runtime

Choose another managed Node.js version after initialization:

```bash
./aistack runtime add nodejs 24.1
./aistack node --version
```

This selects the latest `24.1.x`, even if another version is installed. Without a version argument, the installer still runs and selects `AISTACK_INIT_FORCE_NODE_VERSION` or the latest LTS. NVM reuses an already installed release. More generally, `runtime add` always runs the installer: Rust/Bun replace their runtime directory, while Python delegates to Stella/Miniforge, which may keep an existing installation.

_"I want to choose the core Node.js runtime version during initialization."_

```bash
AISTACK_INIT_FORCE_NODE_VERSION=22 ./aistack init
# Or use an exact version:
AISTACK_INIT_FORCE_NODE_VERSION=22.14.0 ./aistack init
```

Without this variable, the latest LTS is installed. See [Node.js](nodejs.md#choosing-the-core-nodejs-version).

_"I want to set a npm registry for the internal Node.js runtime."_

```
cd aistack-cli
./aistack npm config set registry https://registry.local.org/ -g
```

_"When I init AIStack, which will install Node.js runtime and some npm packages, I want to set a npm registry for the internal Node.js runtime."_

```
export AISTACK_INIT_FORCE_NPM_REGISTRY="https://registry.local.org/"
cd aistack-cli
./aistack init
```

## Case 13 : install gemini-cli

_"I want to install gemini-cli from scratch and make it accessible from all my bash session"_

**_gemini-cli installation, register for bash and launch_** :
```
cd aistack-cli
./aistack gc install
./aistack gc info
./aistack gc register bash
```
**_in another bash session, launch_** :
```
gemini
```

## Case 14 : gemini-cli and local MCP server

_"I want to register intoto gemini-cli installation, a local MCP server calculator to do some maths"_

**_register local MCP server calculator for gemini-cli_** :
```
cd aistack
./aistack gc mcp calculator install
```

## Case 15 : inventory AI tools with Geiger

After initializing AIStack once with `./aistack init`:

```bash
./aistack geiger install
./aistack geiger launch -- --help
./aistack geiger launch /path/to/project -- --json inventory.json
```

See [Geiger](geiger.md) for launcher registration, scan scope and limitations.
