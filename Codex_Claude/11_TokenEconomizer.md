# **2. TokenEconomizer for Desktop Applications**

[Official GitHub repository](https://github.com/microsoft/TokenEconomizer?utm_source=chatgpt.com)

## **Common preparation**

Run once in your system terminal:

```
mkdir -p ~/tools
cd ~/tools
git clone https://github.com/microsoft/TokenEconomizer.git
```

Requirements: Git and Python 3.10+.

## **Claude Code Desktop**

### **Installation**

Open Claude Desktop → **Code** → select your local project.

Enter these commands in the Claude Code prompt, replacing the path with your actual absolute path:

```
/plugin marketplace add /absolute/path/to/TokenEconomizer
/plugin install tokeneconomizer@tokeneconomizer
```

Alternatively, use **+ → Plugins → Browse plugins** after registering the marketplace.

Select **User scope** to enable it across all projects. Start a new session.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **Initialization**

```
/tokeneconomizer:status
/tokeneconomizer:toolprune refresh-catalog
```

### **Usage**

```
/tokeneconomizer:status
/tokeneconomizer:config
/tokeneconomizer:microskills
/tokeneconomizer:toolprune
```

## **Codex Desktop**

### **Installation**

Register the marketplace in your system terminal:

```
codex plugin marketplace add ~/tools/TokenEconomizer
```

Then:

1. Restart Codex Desktop.
2. Open **Plugins Directory**.
3. Select the `tokeneconomizer` marketplace.
4. Install TokenEconomizer.
5. Review and approve its hooks.
6. Start a new session.

OpenAI officially supports installing local marketplace plugins through its desktop application.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.openai.com\&sz=32)

OpenAI Developers+1



If the marketplace is unavailable in the desktop interface, try installing through the terminal:

```
codex plugin add tokeneconomizer@tokeneconomizer
```

### **Usage**

Enter these commands in the Codex prompt:

```
$tokeneconomizer:status
$tokeneconomizer:config
$tokeneconomizer:microskills
$tokeneconomizer:toolprune
```

## **3. Recommended TokenEconomizer settings**

| Mechanism    | Default | Recommendation |
| ------------ | ------- | -------------- |
| Tool pruning | ON      | ON             |
| Loop guard   | ON      | ON             |
| Micro-skills | OFF     | Initially OFF  |

## **4. Check statistics without consuming model tokens**

**Claude Code:**

```
~/.tokeneconomizer/bin/te --host claude status
```

**Codex:**

```
~/.tokeneconomizer/bin/te --host codex status
```

Run these commands from your project directory.

