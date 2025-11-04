Aim:
To configure a UI Policy in ServiceNow that hides the Notes section in the Incident form when the Incident state is set to In Progress.

Apparatus Required:

ServiceNow Instance

Internet Browser (Chrome/Firefox)

Login Credentials with admin or UI policy access

Procedure:

Login to the ServiceNow instance using valid credentials.

In the Application Navigator, type UI Policies and select UI Policies under the System UI module.

Click on New to create a new UI Policy.

Enter the following details:

Table: Incident [incident]

Short Description: Hide Notes when State = In Progress

In the Conditions section:

      Field: State
      
      Operator: is
      
      Value: In Progress

Scroll down to the UI Policy Actions related list and click New.

In UI Policy Actions, configure:

    Field Name: Work Notes (or Additional Comments/Notes section field)

    Set Visible = False
    
    Set Mandatory = False

Save the UI Policy Action and Submit.

Finally, click Save/Update on the UI Policy record.

Open an Incident form and change State to In Progress to verify functionality.

Result:
A UI Policy was successfully created and configured to hide the Notes section on the Incident form when the State is set to In Progress.
