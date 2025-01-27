# License
The Alphabees Moodle Plugin is licensed under the GNU General Public License v3.0 (GPLv3). This means that the plugin's source code is open-source, freely available, and can be modified or redistributed in accordance with the terms outlined in the GPLv3. For more details, see the LICENSE file included in the repository.

## Proprietary Components
While the plugin itself is open-source, it integrates with the Alphabees Chat Widget, a proprietary, externally hosted JavaScript file. The source code for this widget is not open-source and remains under Alphabees' proprietary license.

## Why Proprietary?
Centralized Management: The widget's state and versioning are managed on our servers to ensure consistency and compatibility across plugins for different LMS platforms. This approach reduces maintenance overhead and ensures a seamless user experience.
Sustainability: The chat widget is part of our business model, generating revenue that enables us to finance ongoing development and provide continuous improvements to both the widget and the plugin.
Intellectual Property Protection: The widget includes proprietary features and technology critical to our platform.
How It Works
The plugin dynamically loads the chat widget script from Alphabees' servers.
This external script handles API key validation, bot configuration, and UI rendering.