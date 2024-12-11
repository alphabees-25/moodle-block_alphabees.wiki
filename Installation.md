# Installation  

The **Alphabees Moodle Plugin** can be installed in three steps:  
1. **Direct Installation via Moodle Plugin Directory (Recommended)**  
2. **Installation via Moodle's Built-in Plugin Installer (ZIP file)**  
3. **Manual Installation**  

Follow the instructions below to ensure a smooth installation.

---

## Variant 1: Direct Installation via Moodle Plugin Directory (Recommended)  

### Step-by-Step Guide  

1. **Log in to your Moodle site**:  
   - Access the Moodle admin interface as an administrator.

2. **Go to the Plugin Installer**:  
   - Navigate to **Site Administration > Plugins > Install Plugins**.

3. **Search for the Alphabees Plugin**:  
   - In the Plugin Directory section, search for *"Alphabees Moodle Plugin"*.

4. **Install the Plugin**:  
   - Click the **Install now** button next to the plugin listing.
   - Moodle will download and verify the plugin.
   - Follow the on-screen prompts to finalize the installation.

5. **Post-Installation Steps**:  
   - After installation, go to **Site Administration > Plugins > Blocks > Alphabees** to configure the plugin.  
   - Enter your API key from the [Alphabees Portal](https://portal.alphabees.de) (see Configuration).  
   - Add the Alphabees block to your desired courses or pages (see Usage).

---

## Variant 2: Installation via Moodle's Built-in Plugin Installer (ZIP file)  

If the plugin is not yet available in the Moodle Plugin Directory, you can install it manually via Moodle’s **Plugin Installer** using the ZIP file.  

### Step-by-Step Guide  

1. **Download the Plugin ZIP File**:  
   - Visit the [Alphabees Moodle Plugin GitHub Repository](https://github.com/LErdweg/moodle-block_alphabees).  
   - Download the plugin as a ZIP file.  

2. **Log in to Your Moodle Site**:  
   - Access your Moodle admin panel with admin privileges.  

3. **Upload the ZIP File**:  
   - Navigate to **Site Administration > Plugins > Install Plugins**.  
   - Drag and drop the ZIP file into the upload field or click **Choose a file...** to upload it.  

4. **Verify the Plugin**:  
   - Moodle will check the ZIP file to ensure it’s valid and compatible.  
   - If there are no errors, click **Install plugin**.  

5. **Complete the Installation**:  
   - Follow the on-screen instructions to complete the installation.  
   - After installation, go to **Site Administration > Plugins > Blocks > Alphabees** to configure the plugin.

---

## Variant 3: Manual Installation  

If necessary, you can manually install the plugin by placing its files directly in the Moodle file system.  

### Step-by-Step Guide  

1. **Download the Plugin ZIP File**:  
   - Visit the [Alphabees Moodle Plugin GitHub Repository](https://github.com/LErdweg/moodle-block_alphabees).  
   - Download the plugin as a ZIP file.  

2. **Extract the ZIP File**:  
   - Extract the contents of the ZIP file.  
   - Ensure the extracted folder is named `alphabees`.  

3. **Copy the Plugin Files**:  
   - Place the `alphabees` folder into the `/blocks/` directory of your Moodle installation.  
   - Example path: `/var/www/html/moodle/blocks/alphabees`.

4. **Complete the Installation**:  
   - Log in to your Moodle admin interface.  
   - Navigate to **Site Administration > Notifications**.  
   - Follow the on-screen prompts to finalize the installation.  

---

## Verifying the Installation  

After completing the installation (via any method):  
1. **Check the Plugins Overview**:  
   - Go to **Site Administration > Plugins > Plugins Overview**.  
   - Ensure the Alphabees plugin is listed and enabled.  

2. **Test the Plugin**:  
   - Add the block to a course and verify its functionality.  
   - Ensure the chat widget is visible and connects to the AI tutor correctly.  

---

## Troubleshooting  

### **The plugin isn’t visible in the Plugins Overview. What should I do?**  
- Ensure the plugin folder is named `alphabees` and placed in the `/blocks/` directory.  
- Check that the plugin ZIP file matches your Moodle version requirements.  

### **I received an error during installation. What should I do?**  
- Verify that your Moodle version is supported.  
- Ensure file permissions on the `/blocks/` directory allow the plugin to be read and executed.  

---

## Next Steps  

- [Configure the Plugin] to set up your API key and customize the widget.  
- [Add and Use the Plugin] to start integrating AI tutors in your Moodle environment.  

For further help, contact us at [support@alphabees.de](mailto:support@alphabees.de).  

