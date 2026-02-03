# Ansible structure:

## Structure of the playbook:

1. Task name
2. FQCN
3. Vars

### Task Name:

Format of the task name has to follow below standards:

1. Task name should **`explain the functionality`** of the task itself
2. To satisfy the `ansible lint`, ensure task name always starts with **`capital`** letter.

<aside>
💡

Will revisit this 

</aside>

### FQCN:

All the modules that are used in the playbook or in the roles - tasks always need to follow FQCN [Fully Qualified Collection Name]

1. Even if a modules is used from the self(custom) built collection - ensure to use FQCN

### Vars:

*Variable is an important part of ansible playbook development.*

![image.png](Readme_support_info/image.png)

Variables are used in multiple ways and places:

1. Playbook → `vars / vars_files`  **- `pl_var`**
2. Playbook → `Register`  **- `pl_reg`**
3. Playbook → `Extra vars`   #External input value passed as variable to the playbook on the run time **`pl_ext`  - `map_`**
4. Playbook → `set_facts`
5. Playbook/Roles → Tasks → `vars`  
6. Roles →
    1. `vars_files`
    2. `Input` passed from playbook to role
    3. `set_fact` 
    4. `register`

---

---

1. **Playbook → vars / vars_files - `pl_var`**
    1. Playbook vars : are **`predefined`** variables that are defined a head of playbook.
    2. **Structure(format)**:  
        1. pl_var_<variable>
    3. Examples:
        1. pl_var_username
        2. pl_var_jira_certificate
2. Playbook → `Register` - **`pl_reg`**
    1. Playbook register : are used in registering the output from the task.
    2. **Structure(format)**:  
        1. pl_reg_<variable>
    3. Examples:
        1. pl_reg_api_output
        2. pl_reg_jira_data
3. Playbook → `Extra vars`  - **`pl_ext`**
    1. Playbook extra vars : are used as a external variable provided to the playbook before running. which need to be mapped with the playbook variable - **`map_`<pl_ext_variable>** in the vars session of the playbook. 
    2. **Structure(format)**:  
        1. pl_ext_<variable>
    3. Examples:
        1. map_api_pass: "{{ pl_ext_api_pass | default('NA') }}"
        2. map_api_user: "{{ pl_ext_api_user | default('NA')  }}"
        3. pl_ext_api_password
    
    ```yaml
    ---
    - name: cosods
      vars:
        pl_var_jira_certificate: false
        map_api_pass: "{{ pl_ext_api_pass | default('NA') }}"
        map_api_user: "{{ pl_ext_api_user | default('NA')  }}"
      tasks:
        - name: Login and get the token 
          uri:
            url: "https://sample.com/auth"
            body: |
              name: {{ map_api_user }}
              password: {{ map_api_pass }}
            mothod: POST
            
            ...
            ..
            ..
            ...
            
         - name: Login and get the token 
           uri:
            url: "https://sample.com/auth"
            body: |
              name: {{ map_api_user }}
              password: {{ map_api_pass }}
            mothod: POST
            
    ```
    
4. Playbook → `set_facts`  - **`pl_set`**
    1. Playbook set facts : are used as a run time variable.
    2. **Structure(format)**:  
        1. pl_set_<variable>
    3. Examples:
        
        ```yaml
        pl_set_hostname: “{{ ansible_facts.hostname }}”
        ```
        
5. Playbook/Roles → Tasks → `vars` **`_set`**
    1. Playbook - Tasks:  vars which can be used in the vars on the tasks
    2. **Structure(format)**:  
        1. _<variable>
    3. Examples:
    
    ```yaml
    - name: Store the data as a list
      loop: "{{ pl_reg_api_output.results | default([]) }}"
      ansible.builtin.set_fact:
        pl_set_data: "{{ pl_set_data  | default([]) + [ **_data** ] }}"
      vars:
        **_data**: "{{ item.data }}"
    ```
    
6. Roles →
    1. `vars_files`
    2. `Input` passed from playbook to role
    3. `set_fact` 
    4. `register`

1. `vars_files`   —> **`ro_var`**
    1. Playbook vars : are **`predefined`** variables that are defined ahead of role.
    2. **Structure(format)**:  
        1. ro_var_<variable>
    3. Examples:
        1. ro_var_username
        2. ro_var_jira_certificate
2. `Input` passed from playbook to role - **`inp_`**
    1. Role Input vars : are the variable that are passed to make the role take any input if required.
    2. **Structure(format)**:  
        1. inp_<variable>
    3. Examples:
        1. inp_username
        2. inp_jira_certificate
        
        ```yaml
        - name: Include the role to process the data
          ansible.builtin.include_role:
            name: 001_data_processing
            tasks_from: 001_fetch_account.yaml # 
          loop: "{{ pl_set_process }}"
          loop_control:
            loop_var: inp_data
          #vars:  
          #  inp_data: "{{ inp_data }}
            
        - name: Include the role to process the data 002
          ansible.builtin.include_role:
            name: 001_data_processing
            tasks_from: 002_fetch_bank_data.yaml
          loop: "{{ pl_set_process }}"
          vars:
            inp_name: "{{ item.name }}"
            inp_id: "{{ item.id }}"
            inp_job: "{{ item.job }}" 
        ```
        
    4. Now map this input variable in the starting of the tasks. 
    
    ```yaml
    ---
    - name: Mapping the input variable to local variabe
      ansible.builtin.set_fact:
        ro_map_name: "{{ inp_name }}" #<Description of the var: only string  >
        ro_map_id: "{{ inp_id }}" #<Description of the var: only number from 1 to 100>
        ro_map_job: "{{ inp_job }}" #<Description of the var: only string  >
    ```
    
3. `set_fact`  - **`ro_set`**
    1. Role Task set facts : are used as a run time variable.
    2. **Structure(format)**:  
        1. ro_set_<variable>
    3. Examples:
        
        ```yaml
        ro_set_hostname: “{{ ansible_facts.hostname }}”
        ```
        
4. `register`  -  **`ro_reg_`**
    1. Role task register : are used in registering the output from the task in the roles
    2. **Structure(format)**:  
        1. ro_reg_<variable>
    3. Examples:
        1. ro_reg_api_output
        2. ro_reg_jira_data

<aside>
💡

Don’t try to add more then what is required - don’t over crowd  the role with multiple tasks unless it is necessary. 

</aside>

---

---

## Creation of new Role

How to create a new role from scratch the standard way!…! 

### Naming standards:

**`Roles`** should be named starting with the 3 digit serial number, and also the same applies for the **`task`** that are inside the roles.  

```yaml
playbooks
roles
  |---- **001_**fetch_info
				  |- tasks
				      |- main.yaml
				      |- **001_**run_fetch_command.yaml
				      |- **002_**run_main_process.yaml
				  |- vars
				      |- main.yaml
				  |- defaults
				  |- files
				  |- templates
  |---- **002_**fetch_info
				  |- tasks
				  |- vars
				  |- defaults
  |---- **003_**fetch_info
  | ...
  | ...
  | ...
  |---- **00X_**fetch_info
				  |- tasks
				  |- vars
				  |- defaults
				  |- files
```

### Variable files standards:

each variable in the **`vars/main.yaml`** or  **`defaults/main.yaml`**  file of the role has to be starting with the **`ro_var_<name>`**

### Roles and tasks files:

Always the role need to get input from the playbooks as below format and also always the standards variable name need to be used. 

**`inp_<name>`**

Always the starting of the tasks need to be a mapping set_fact task, need to map the input variable to the locally used variable. 

 

```yaml
**# File name 001_**run_fetch_command.yaml
---
- name: Mapping the Input variables
  ansible.builtin.set_fact:
    ro_map_name: "{{ inp_001_name }}"
    ro_map_user: "{{ inp_001_user }}"
    
- name: Include the new task
  include_tasks:
    name: 002_sample.yaml
  vars:
    inp_002_name: "{{ ro_map_name }}"
..
..
..
- name: Get the API output
  ansible.builtin.rui:
  register: ro_reg_output
- name: Mapping the Output variables
  ansible.builtin.set_fact:
    ro_set_<variable>: "{{ }}"
..
..
..
..

- name: Mapping the Output variables
  ansible.builtin.set_fact:
    out_<Role ID>_<**Tasks ID if have one**>_name: "{{ inp_name }}"
    out_<Role ID>_<**Tasks ID if have one**>_user: "{{ inp_user }}"
    out_**001**_**001**_data: "{{ ro_set_data.out }}"
    out_001_001_api_output: "{{ ro_reg_output }}"
```