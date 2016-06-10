# explanations for playbooks
## vsphere_guest states
```
state: present/powered_on/powered_off/absent
```
## vars_prompt: 
(Any value can be prompted like below.)
```
vars_prompt:
    - name: "vcenter_hostname"
      prompt: "Enter vcenter hostname"
      private: no
      default: "vcsa"
    - name: "vcenter_user"
      prompt: "Enter vcenter username"
      private: no
    - name: "vcenter_pass"
      prompt: "Enter vcenter password"
      private: yes 
```
#



