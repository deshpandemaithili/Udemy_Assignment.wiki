Welcome to the Udemy_Assignment wiki!

1 Concept - 
5 tasks
1 reference
1 graphic

# Induction process for IDD interns and new joinees
When a new member joins the IDD team, you need to ensure a structured transfer of information about the Document Development Lifecyle, tools for documentation, policies, and process guidelines that are specific to the BMC IDD team. The induction should also highlight the style guide and the content model that the team uses. However, the new member might start with documenting the product gradually. To help them learn the BMC processes and documentation style, there are tasks like addressing comments, adding links, and documenting defects which will expose them to the product and existing documentation.

## Before you begin
1. Get editing permissions for all the versions of the product documentation.
2. Understand the guidelines and timelines to respond to customer comments.
3. Ensure that the **Watch space** option is enabled for your User ID.

## To address customer comments
1. When you receive a new comment, understand if the comment needs SME inputs. 
2. If you need to check with an SME, reply to the comment as per the comments guidelines.
3. Mark the comment as **Acknowledged**
4. Reach out to the respective SME and inform them that you need their input to respond to a customer comment.
5. Set up a meeting to discuss the comment and an appropriate response to it. There might be two outcomes of the discussion - 
    * Direct response to the customer query. 
    * Changes to the topic.
6. In case of a direct response, reply to the comment as per the guidelines.
7. In case of changes to the topic, reach out to your Team Lead or Manager for the net course of action.

### Note
At any point, if there is a doubt, reach out to your Team Lead or Manager for clarification.

## To add cross-space links in the links library
1. From the latest version in the master space, go to _inclusions_linkslibrary__spacename_ > _spacename_NW2_LinksLibrary > Edit
2. At the bottom of the list of multiexcerpt macros, add a new **Multiexcerpt** macro.
3. In the macro window, enter the name for the macro without any spaces and click **Save**.
4. Place the cursor inside the macro, and add the **Link in new window** macro.
5. Enter the link in the format _spacenameVersion:<exact topic title>_.
6. Enter the Link text and preview the link in the **Preview** pane.
7. Click **Save**

## To add cross space links in a topic
1. Ensure the topic link exists in the links library of the current space.
2. In the topic, place the cursor where you want to add the cross-space link.
3. Add the **Multiexcerpt include** macro.
4. Enter the master space link of the links library of the current space.
5. Enter the exact name of the multiexcerpt as it appears in the links library.
6. Preview the link in the **Preview** pane and click **Save**.

## To add new defect to the Known and Corrected issues table
1. Extract a defects report from Milkbone for the current open issues
2. Select the open defects that are either Sev-1 or Sev-2.
3. Copy the defect ID from the report and paste it in the ID field in **New search** in Milkbone
4. In the **Defect Summary** field, click on the details button ![Defect Summary](https://www.shareicon.net/data/128x128/2016/04/03/743930_button_512x512.png)
5. Read the defect and extract crucial information of the defect. 
6. In the Issues Table, under appropriate columns, enter the component name where the defect is observed, document the defect as per the defect documentation guidelines, enter the Defect ID, and the product version which is experiencing this defect.
7. Submit this defect documentation for peer review.

## Related topics
* [Comments guidelines](https://docs.bmc.com/docs/display/wa/Comments+policy+and+responding+to+comments)
* [Links library](https://docs.bmc.com/docs/display/acMaster/_inclusionsLibrary_ac)
* [Defect documentation](https://docs.bmc.com/docs/iddcentral/developing-known-and-corrected-issues-content-265881774.html)
