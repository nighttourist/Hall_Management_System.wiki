Use Case: Create Notice
Actor: Hall Administrator
### Preconditions:
- The Hall Administrator is logged into the system.
- The Hall Administrator has the necessary permissions to create notices.
### Postconditions:
- A new notice is successfully created and added to the notice board.
### Main Success Scenario:
1. The Hall Administrator accesses the system and navigates to the administrative dashboard.
2. The system presents the available administrative actions, including the option to create a notice.
3. The Hall Administrator selects the "Create Notice" option.
4. The system displays a form for entering notice details. 
      ### ### Alternative Scenario A:
        - The Hall Administrator decides not to create a notice:
          a. The Hall Administrator cancels the notice creation process, and the system returns to the administrative dashboard.
5. The Hall Administrator fills in the required notice details:
   - Title: [Enter the title of the notice]
   - Description: [Enter the description of the notice]
   - Category: [Select a category from the provided options]
6. The Hall Administrator may optionally attach files or links to the notice for additional information.
7. The Hall Administrator submits the notice creation form.
      ### ### Alternative Scenario B:
         - If required fields are not filled or validation fails:
           a. The system displays error messages indicating the validation issues.
           b. The Hall Administrator corrects the errors and resubmits the form.
8. The system validates the entered information, ensuring that all required fields are filled and attachments are valid.
9. The system creates a new Notice object with the provided details and adds it to the notices list of the Notice Board class.
      ### ### Alternative Scenario C:
        - If the notice cannot be added to the notice board due to technical issues:
          a. The system displays an error message indicating that the notice creation has failed.
          b. The Hall Administrator is presented with the option to retry or return to the administrative dashboard.
10. The system displays a confirmation message indicating that the notice has been successfully created and added to the notice board.