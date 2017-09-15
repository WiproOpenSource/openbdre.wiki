## Process Template

Process Template is a feature that helps in automated creation of multiple processes or jobs that share a similar structure (same no.of steps, same workflow structure etc). It also creates properties for the newly created jobs based on the properties defined in properties template.

Refer to the following scenarios to get a thorough understanding of this feature.

### Scenario 1: 

How to define a new process template?

1) Go to the process template page in the BDRE UI (md-ui/pages/processtemplate.page).

2) Add process and steps in the template, the same way you would do in the process page. Refer to the following figure.

![adding_a_process_template](https://gitlab.com/bdre/documentation/uploads/73ecc1ffc19fecd03626a83d22562b23/adding_a_process_template.PNG)

3) Then click on the 'create' button to create a new process of the same structure. The create button will prompt you to enter the name and description for the process to be created as follows. Enter details and click 'create from template'.

![create_from_template](https://gitlab.com/bdre/documentation/uploads/54494d9c97f794f985ac81759b22a414/create_from_template.PNG)

4) Go to the process page to check the newly created process.

![new_process](https://gitlab.com/bdre/documentation/uploads/f387aacf6cd47aed2ac2c1dbd6f90b52/new_process.PNG)


5) Similarly, you can create as many such processes as you want. I am adding another such process with name 'CLU IN'.


### Scenario 2: 

How to make changes to all the processes created through a given template?

1) Go to the process template page and make any changes you need to a given template. (Edit restartability, next_process_id,process_type etc. and save) . In this case I am changing the Next field of 182,183 template ids.

![changed_structure_of_template](https://gitlab.com/bdre/documentation/uploads/cca95ef82c2f5d284d3c69fda76f1067/changed_structure_of_template.PNG)

2) Click on the 'apply' button for the changes to reflect in the process page for all corresponding processes.

![apply_changes](https://gitlab.com/bdre/documentation/uploads/518ce4b280e109ddca51c35a25940632/apply_changes.PNG)


![changes_reflected_in_process_2](https://gitlab.com/bdre/documentation/uploads/209126deb7e2eb4438b3d907801ac799/changes_reflected_in_process_2.PNG)


![changes_reflected_in_process](https://gitlab.com/bdre/documentation/uploads/1e25b750f6586e798e1dfb62118f2bf0/changes_reflected_in_process.PNG)


3) Note that the changes made in name and description of template do not change the actual name and description of the corresponding processes in process table.


### Scenario 3:

How to add or remove a step for all the processes of a given template.

1) Go to the process template page and add or remove the step and click 'apply'. This will change the corresponding processes in the process page. In this case I am adding a step named 'child4 of 182'.

![adding_child4](https://gitlab.com/bdre/documentation/uploads/79ac381877c57cdf223254a6812ff4cd/adding_child4.PNG)

![extra_process_reflected](https://gitlab.com/bdre/documentation/uploads/9ecbd179da530c330c41525ab924e567/extra_process_reflected.PNG)



### Scenario 4: 

How to add properties to a template and reflect the same for the corresponding processes?

1) Go to the properties template page in the BDRE UI (md-ui/pages/propertiestemplate.page).

2) Define any number of properties for as many templates defined in the process template as you want.
I am adding two properties for the template id 183 as follows.

 ![properties_template](https://gitlab.com/bdre/documentation/uploads/593118706ac1259736aad5743174f7d0/properties_template.PNG)

3) Now to apply these properties to the existing processes in process table, go back to the process template page and click on 'apply'.

This will add the above properties to the corresponding processes.

![proeprties_added_to_existing_ones](https://gitlab.com/bdre/documentation/uploads/f2a940b0bf9ed310b73ccbfdacff0bad/proeprties_added_to_existing_ones.PNG)

4) If you want to create a new process from template and populate the properties,just click on 'create' button. This will automatically add the properties to the newly created process.

![new_process_with_props](https://gitlab.com/bdre/documentation/uploads/40d9e8b3389bd5af24db90c02c7ee043/new_process_with_props.PNG)

![newly_added_process_with_props](https://gitlab.com/bdre/documentation/uploads/669a526bf7da048637ee2eb60c97f19a/newly_added_process_with_props.PNG)

![props_added_for_new_process](https://gitlab.com/bdre/documentation/uploads/9fed90a5b67c6f081eecd91525650fa1/props_added_for_new_process.PNG)


### Scenario 5: 

How to add or remove a property for all steps belonging to a given template? 

1) Go to the properties template page and add or remove a property to one or more of the steps. Then click 'apply'. In this step, I am adding a property to 183.

![extra_property](https://gitlab.com/bdre/documentation/uploads/4e6610812dd4656844fef476cae8615d/extra_property.PNG)

![apply_changes_after_adding_prop](https://gitlab.com/bdre/documentation/uploads/0bfe59e0b25508cebd018375e584bf78/apply_changes_after_adding_prop.PNG)

![props_added](https://gitlab.com/bdre/documentation/uploads/bd9ba2388b09ac3d04e244393bd7a9bf/props_added.PNG)
