# Installation Guide

This guide will walk you through the steps to install and set up MemoryMesh on your system.

## Prerequisites

Before you begin, make sure you have the following installed:

*   **Node.js:** Version 18 or higher. You can download it from [nodejs.org](https://nodejs.org/). Verify your installation by running `node -v` in your terminal.
*   **npm:** Usually included with Node.js. Verify by running `npm -v` in your terminal.
*   **Claude for Desktop:** Make sure you have the latest version installed from [claude.ai/download](https://claude.ai/download).

## Installation Steps

1. **Clone the Repository:**

    Open your terminal or command prompt and run the following command to clone the MemoryMesh repository from GitHub:

    ```bash
    git clone https://github.com/CheMiguel23/memorymesh.git
    ```

    Then, navigate to the cloned directory:

    ```bash
    cd memorymesh
    ```

2. **Install Dependencies:**

    Install the required Node.js packages using npm:

    ```bash
    npm install
    ```

3. **Build the Project:**

    Compile the TypeScript code into JavaScript and prepare the necessary files:

    ```bash
    npm run build
    ```

    This command will create a `dist` directory containing the compiled code, schemas, and default data files.

4. **Configure Claude for Desktop:**

    *   Open your Claude for Desktop configuration file:
        *   **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
        *   **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

        If the file doesn't exist, create it.

    *   Add an entry for `memorymesh` to the `mcpServers` section:

        ```json
        "mcpServers": {
          "memorymesh": {
            "command": "node",
            "args": ["/ABSOLUTE/PATH/TO/YOUR/PROJECT/memorymesh/dist/index.js"]
          }
        }
        ```

        **Important:** Replace `/ABSOLUTE/PATH/TO/YOUR/PROJECT/` with the actual **absolute path** to your `memorymesh` project directory.

        **Example (macOS):**

        ```json
        "mcpServers": {
          "memorymesh": {
            "command": "node",
            "args": ["/Users/yourusername/Projects/memorymesh/dist/index.js"]
          }
        }
        ```

        **Example (Windows):**

        ```json
        "mcpServers": {
          "memorymesh": {
            "command": "node",
            "args": ["C:\\Projects\\memorymesh\\dist\\index.js"]
          }
        }
        ```

5. **Restart Claude for Desktop:**

    Completely restart the Claude for Desktop application for the changes to take effect.

## Verification

After restarting Claude for Desktop, follow these steps to verify that MemoryMesh is installed and running correctly:

1. Open a new chat in Claude for Desktop.
2. Look for the MCP plugin icon <img src="https://mintlify.s3.us-west-1.amazonaws.com/mcp/images/claude-desktop-mcp-plug-icon.svg" width="20px" style="vertical-align: middle;" /> in the top-right corner of the chat window, next to the settings icon. If you see the icon, your configuration is likely correct.
3. Click the <img src="https://mintlify.s3.us-west-1.amazonaws.com/mcp/images/claude-desktop-mcp-plug-icon.svg" width="20px" style="vertical-align: middle;"/> icon. You should see "memorymesh" listed among the connected servers.
4. Click the <img src="https://mintlify.s3.us-west-1.amazonaws.com/mcp/images/claude-desktop-mcp-hammer-icon.svg" width="20px" style="vertical-align: middle;"/> (hammer) icon. You should see a list of available tools (e.g., `add_npc`, `update_npc`, `delete_npc`, etc.), indicating that your server is working and exposing tools correctly.

## Troubleshooting

If you encounter any issues during installation, refer to the [Troubleshooting](Troubleshooting) section in the main wiki or the more detailed [Debugging Guide](/docs/tools/debugging). You can also seek help in the [Discussions forum](https://github.com/CheMiguel23/MemoryMesh/discussions).

## Alternative Installation: Using Smithery

You can also install MemoryMesh for Claude Desktop automatically using [Smithery](https://smithery.ai/protocol/memorymesh):

```bash
npx @smithery/cli install memorymesh --client claude
```

## Next Steps

Now that MemoryMesh is installed, you can start exploring its features:

*   [Creating Schemas](Creating-Custom-Schemas): Learn how to define your own data structures.
*   [Using Tools](Using-Tools): Discover how to interact with the knowledge graph through tools.
*   [Memory Viewer Guide](Memory-Viewer-Guide): Get familiar with the Memory Viewer tool for visualizing your data.
*   [Example Use Cases](Example-Use-Cases): Explore how MemoryMesh can be used in different scenarios.