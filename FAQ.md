# FAQ  

Here are some frequently asked questions about the **Alphabees Moodle Plugin** to help you get started and troubleshoot common issues.

---

## General  

### **What is the Alphabees Moodle Plugin?**  
The Alphabees Moodle Plugin is an AI-powered chat widget that integrates directly into Moodle. It allows admins to place AI tutors on specific pages or courses, providing real-time, customizable AI assistance.  

### **Do I need to create an account on the Alphabees Portal to use this plugin?**  
Yes, you need an account on the [Alphabees Portal](https://portal.alphabees.de) to generate an API key, create AI tutors, and customize chat widgets.  

---

## Installation  

### **How do I install the plugin?**  
You can install the plugin in two ways:  

1. **Via Moodle Plugin Directory** (recommended):  
   - Go to **Site Administration > Plugins > Install Plugins** in your Moodle site.  
   - Search for *"Alphabees Moodle Plugin"* in the Plugin Directory.  
   - Click **Install now** and follow the on-screen instructions.  

2. **Manual Installation**:  
   - Download the ZIP file for the plugin.  
   - Extract the `alphabees` folder into the `/blocks/` directory of your Moodle installation.  
   - Navigate to **Site Administration > Notifications** to complete the installation.  

### **Are there any post-installation steps?**  
Yes, after installing the plugin, you need to:  
1. Log in to the [Alphabees Portal](https://portal.alphabees.de) and generate an API key.  
2. Enter the API key into the plugin settings under **Site Administration > Plugins > Blocks > Alphabees**.  
3. Add the Alphabees block to your Moodle courses or pages and select an AI tutor.  

---

## Configuration  

### **How do I get an API key?**  
Log in to the Alphabees Portal and navigate to the **API Keys** section to generate and copy your API key. This key is required to connect the plugin with Alphabees services.  

### **Where do I configure the plugin settings?**  
Plugin settings are located in Moodle under **Site Administration > Plugins > Blocks > Alphabees**.  

---

## Usage  

### **How do I add the AI tutor to a course?**  
1. Turn editing on in your Moodle course.  
2. Add the Alphabees AI Tutor block from the block menu.  
3. Select the desired AI tutor from the dropdown in the block settings.  
4. Save the settings.  

### **Can I use different AI tutors in different courses?**  
Yes, you can assign different AI tutors to each block you add. Simply select the desired tutor in the block settings for that course.  

---

## Privacy and Security  

### **Does the plugin store user data?**  
No, the plugin does not store any user data or personal information. It processes chat history session-based using non-personal session IDs and deletes all session data after use.  

### **Is the plugin GDPR compliant?**  
Yes, the plugin fully complies with GDPR requirements. Data is encrypted at rest (AES-256) and in transit (TLS 1.2+), and all servers operate within European data centers.  

### **Are chat interactions used to train AI models?**  
No, your data is not used to train AI models.  

---

## Troubleshooting  

### **The chat widget is not appearing in my course. What should I do?**  
- Ensure the plugin is installed correctly via Moodle’s plugin installer or manually in the `/blocks/` directory.  
- Verify that the API key is entered in the plugin settings.  
- Check the block settings to ensure an AI tutor is selected.  

### **I’m receiving an error about the API key. What should I check?**  
- Make sure the API key entered in the plugin settings matches the key generated in the Alphabees Portal.  
- Verify your server can connect to the Alphabees Portal.  

### **Can I adjust the behavior of the AI tutor?**  
Yes, you can customize the tutor's behavior (tone, engagement, strict topic mode, etc.) through the Alphabees Portal. These settings will reflect in the tutor’s responses in Moodle.  

---

## Support  

For additional help, contact us at [support@alphabees.de](mailto:support@alphabees.de).  

