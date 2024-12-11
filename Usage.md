# Usage  

The **Alphabees Moodle Plugin** enables you to integrate AI tutors seamlessly into your Moodle courses. Follow this guide to make the most of the plugin.

---

## Adding the Alphabees Block to a Course  

1. **Turn Editing On**:  
   - Log in as an admin or teacher with editing rights.  
   - Navigate to the course where you want to add the AI tutor.  
   - Click on **Turn Editing On**.  

2. **Add the Alphabees Block**:  
   - Scroll to the **Add a Block** section in the course.  
   - Select **Alphabees AI Tutor** from the dropdown menu.  

3. **Configure the Block**:  
   - Once the block is added, click the settings icon (⚙️) in the block.  
   - From the dropdown menu, select the AI tutor you’ve created in the [Alphabees Portal](https://portal.alphabees.de).  
   - Save the changes.

4. **Test the Block**:  
   - View the course as a student to ensure the chat widget appears and functions correctly.  
   - Interact with the AI tutor to verify responses.

---

## Using the AI Tutor  

### **Real-Time Interaction**  
Once the block is set up, students can interact with the AI tutor by typing questions or engaging in conversations via the chat widget. The AI tutor provides dynamic, context-aware responses based on:  
- Configured behavior (e.g., tone, engagement).  
- Knowledge bases assigned in the Alphabees Portal.

### **Custom Responses**  
- Responses may include:  
  - Direct answers.  
  - Contextual sources, if enabled.  
  - Real-time web searches (if configured).  

---

## Customization via Alphabees Portal  

### **Chat Widget Styling**  
Customize the chat widget appearance to match your course or organization’s branding:  
- Set colors (primary, secondary, background).  
- Add a logo.  
- Define the placeholder message.  
- Position the widget (bottom-right, bottom-left, center).  

### **AI Tutor Behavior**  
Modify the tutor’s behavior to suit specific use cases:  
- Adjust tone and engagement levels.  
- Enable strict topic mode to limit responses to predefined knowledge bases.  
- Include or exclude sources in responses.  
- Enable real-time web search for dynamic answers.  

### **Knowledge Base Management**  
Assign relevant knowledge bases to each tutor, ensuring they provide accurate, context-specific answers.  

---

## Example Use Cases  

- **Q&A Tutor**:  
   Provide instant answers to common questions, such as course schedules or FAQ topics.  

- **Learning Assistant**:  
   Help students with course content by offering explanations or links to additional resources.  

- **Interactive Training**:  
   Use the AI tutor for simulations or scenario-based learning, customized through the Alphabees Portal.

---

## Troubleshooting  

### **The chat widget isn’t appearing. What should I do?**  
- Ensure the Alphabees block is added to the course and configured with a valid AI tutor.  
- Check that your API key is correctly set in **Site Administration > Plugins > Blocks > Alphabees**.  

### **Students aren’t receiving responses from the AI tutor. What should I check?**  
- Verify that the AI tutor is assigned a knowledge base in the Alphabees Portal.  
- Ensure your server has a stable connection to the Alphabees backend.  

---

## Best Practices  

- **Regularly Update Knowledge Bases**: Keep the assigned knowledge bases up-to-date with relevant course material.  
- **Test the Tutor**: Before deploying the tutor to students, test interactions to ensure it provides accurate and helpful responses.  
- **Monitor Usage**: Review interactions to refine the AI tutor’s behavior and improve its responses.  

---

For more advanced configurations, visit the [Alphabees Portal](https://portal.alphabees.de). If you encounter any issues, check the [Support Page](./Support) or contact [support@alphabees.de](mailto:support@alphabees.de).  
