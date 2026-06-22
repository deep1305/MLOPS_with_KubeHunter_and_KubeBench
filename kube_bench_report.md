# Control: Control Plane Security Configuration (1)
**Node Type:** master

## Section 1.1: Control Plane Node Configuration Files
- **Pass:** 0
- **Fail:** 17
- **Warn:** 4
- **Info:** 0

### 1.1.1 - Ensure that the API server pod specification file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-apiserver.yaml; then stat -c permissions=%a /etc/kubernetes/manifests/kube-apiserver.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/sta...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/manifests/kube-apiserver.yaml 

### 1.1.2 - Ensure that the API server pod specification file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-apiserver.yaml; then stat -c %U:%G /etc/kubernetes/manifests/kube-apiserver.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_sel...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/manifests/kube-apiserver.yaml 

### 1.1.3 - Ensure that the controller manager pod specification file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-controller-manager.yaml; then stat -c permissions=%a /etc/kubernetes/manifests/kube-controller-manager.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError reloc...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/manifests/kube-controller-manager.yaml 

### 1.1.4 - Ensure that the controller manager pod specification file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-controller-manager.yaml; then stat -c %U:%G /etc/kubernetes/manifests/kube-controller-manager.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /us...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/manifests/kube-controller-manager.yaml 

### 1.1.5 - Ensure that the scheduler pod specification file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-scheduler.yaml; then stat -c permissions=%a /etc/kubernetes/manifests/kube-scheduler.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/sta...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/manifests/kube-scheduler.yaml 

### 1.1.6 - Ensure that the scheduler pod specification file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/kube-scheduler.yaml; then stat -c %U:%G /etc/kubernetes/manifests/kube-scheduler.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_sel...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/manifests/kube-scheduler.yaml 

### 1.1.7 - Ensure that the etcd pod specification file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/etcd.yaml; then find /etc/kubernetes/manifests/etcd.yaml -name '*etcd*' | xargs stat -c permissions=%a; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/find)\nError relocating /usr/bin/find: freecon: symbol not found\nError relocating /usr/bin/find: fgetfilecon: symbol not found\nError relocating /usr/bin/find: lsetfilecon: symbol not found\nError relocating /usr/bin/find: ...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/manifests/etcd.yaml 

### 1.1.8 - Ensure that the etcd pod specification file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/manifests/etcd.yaml; then find /etc/kubernetes/manifests/etcd.yaml -name '*etcd*' | xargs stat -c %U:%G; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/find)\nError relocating /usr/bin/find: freecon: symbol not found\nError relocating /usr/bin/find: fgetfilecon: symbol not found\nError relocating /usr/bin/find: lsetfilecon: symbol not found\nError relocating /usr/bin/find: re_compil...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/manifests/etcd.yaml 

### 1.1.9 - Ensure that the Container Network Interface file permissions are set to 644 or more restrictive (Manual)
- **Status:** WARN
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 <path/to/cni/files> 

### 1.1.10 - Ensure that the Container Network Interface file ownership is set to root:root (Manual)
- **Status:** WARN
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root <path/to/cni/files> 

### 1.1.11 - Ensure that the etcd data directory permissions are set to 700 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "DATA_DIR=''\nfor d in $(ps -ef | grep etcd | grep -- --data-dir | sed 's%.*data-dir[= ]\\([^ ]*\\).*%\\1%'); do\n  if test -d \"$d\"; then DATA_DIR=\"$d\"; fi\ndone\nif ! test -d \"$DATA_DIR\"; then DATA_DIR=/var/lib/etcd/default.etcd; fi\nstat -c permissions=%a \"$DATA_DIR\"", output: "Error loading shared library libproc2.so.0: No such file or directory (needed by /usr/bin/ps)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nEr...
- **Remediation:** On the etcd server node, get the etcd data directory, passed as an argument --data-dir, from the command 'ps -ef | grep etcd'. Run the below command (based on the etcd data directory found above). For example, chmod 700 /var/lib/etcd 

### 1.1.12 - Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "DATA_DIR=''\nfor d in $(ps -ef | grep etcd | grep -- --data-dir | sed 's%.*data-dir[= ]\\([^ ]*\\).*%\\1%'); do\n  if test -d \"$d\"; then DATA_DIR=\"$d\"; fi\ndone\nif ! test -d \"$DATA_DIR\"; then DATA_DIR=/var/lib/etcd/default.etcd; fi\nstat -c %U:%G \"$DATA_DIR\"", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libacl.so.1: No such file or directory (needed by /usr/bin/sed)\nError loadin...
- **Remediation:** On the etcd server node, get the etcd data directory, passed as an argument --data-dir, from the command 'ps -ef | grep etcd'. Run the below command (based on the etcd data directory found above). For example, chown etcd:etcd /var/lib/etcd 

### 1.1.13 - Ensure that the admin.conf file permissions are set to 600 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/admin.conf; then stat -c permissions=%a /etc/kubernetes/admin.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not foun...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 600 /etc/kubernetes/admin.conf 

### 1.1.14 - Ensure that the admin.conf file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/admin.conf; then stat -c %U:%G /etc/kubernetes/admin.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not found\nError ...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/admin.conf 

### 1.1.15 - Ensure that the scheduler.conf file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/scheduler.conf; then stat -c permissions=%a /etc/kubernetes/scheduler.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol ...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/scheduler.conf 

### 1.1.16 - Ensure that the scheduler.conf file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/scheduler.conf; then stat -c %U:%G /etc/kubernetes/scheduler.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not found...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/scheduler.conf 

### 1.1.17 - Ensure that the controller-manager.conf file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/controller-manager.conf; then stat -c permissions=%a /etc/kubernetes/controller-manager.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinu...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod 644 /etc/kubernetes/controller-manager.conf 

### 1.1.18 - Ensure that the controller-manager.conf file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/controller-manager.conf; then stat -c %U:%G /etc/kubernetes/controller-manager.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown root:root /etc/kubernetes/controller-manager.conf 

### 1.1.19 - Ensure that the Kubernetes PKI directory and file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "find /etc/kubernetes/pki/ | xargs stat -c %U:%G", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/find)\nError relocating /usr/bin/find: freecon: symbol not found\nError relocating /usr/bin/find: fgetfilecon: symbol not found\nError relocating /usr/bin/find: lsetfilecon: symbol not found\nError relocating /usr/bin/find: re_compile_pattern: symbol not found\nError relocating /usr/bin/find: is_selinux_enabled: symbol not found\nE...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chown -R root:root /etc/kubernetes/pki/ 

### 1.1.20 - Ensure that the Kubernetes PKI certificate file permissions are set to 644 or more restrictive (Manual)
- **Status:** WARN
- **Reason:** failed to run: "find /etc/kubernetes/pki/ -name '*.crt' | xargs stat -c permissions=%a", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/find)\nError relocating /usr/bin/find: freecon: symbol not found\nError relocating /usr/bin/find: fgetfilecon: symbol not found\nError relocating /usr/bin/find: lsetfilecon: symbol not found\nError relocating /usr/bin/find: re_compile_pattern: symbol not found\nError relocating /usr/bin/find: is_selinux_enabl...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod -R 644 /etc/kubernetes/pki/*.crt 

### 1.1.21 - Ensure that the Kubernetes PKI key file permissions are set to 600 (Manual)
- **Status:** WARN
- **Reason:** failed to run: "find /etc/kubernetes/pki/ -name '*.key' | xargs stat -c permissions=%a", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/find)\nError relocating /usr/bin/find: freecon: symbol not found\nError relocating /usr/bin/find: fgetfilecon: symbol not found\nError relocating /usr/bin/find: lsetfilecon: symbol not found\nError relocating /usr/bin/find: re_compile_pattern: symbol not found\nError relocating /usr/bin/find: is_selinux_enabl...
- **Remediation:** Run the below command (based on the file location on your system) on the control plane node. For example, chmod -R 600 /etc/kubernetes/pki/*.key 

## Section 1.2: API Server
- **Pass:** 0
- **Fail:** 24
- **Warn:** 8
- **Info:** 0

### 1.2.1 - Ensure that the --anonymous-auth argument is set to false (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the below parameter. --anonymous-auth=false 

### 1.2.2 - Ensure that the --token-auth-file parameter is not set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Follow the documentation and configure alternate mechanisms for authentication. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and remove the --token-auth-file=<filename> parameter. 

### 1.2.3 - Ensure that the --DenyServiceExternalIPs is not set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and remove the `DenyServiceExternalIPs` from enabled admission plugins. 

### 1.2.4 - Ensure that the --kubelet-https argument is set to true (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and remove the --kubelet-https parameter. 

### 1.2.5 - Ensure that the --kubelet-client-certificate and --kubelet-client-key arguments are set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set up the TLS connection between the apiserver and kubelets. Then, edit API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the kubelet client certificate and key parameters as below. --kubelet-client-certificate=<path/to/client-certificate-file> --kubelet-client-key=<path/to/client-key-file> 

### 1.2.6 - Ensure that the --kubelet-certificate-authority argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by Error relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/...
- **Remediation:** Follow the Kubernetes documentation and setup the TLS connection between the apiserver and kubelets. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --kubelet-certificate-authority parameter to the path to the cert file for the certificate authority. --kubelet-certificate-authority=<ca-string> 

### 1.2.7 - Ensure that the --authorization-mode argument is not set to AlwaysAllow (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --authorization-mode parameter to values other than AlwaysAllow. One such example could be as below. --authorization-mode=RBAC 

### 1.2.8 - Ensure that the --authorization-mode argument includes Node (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not foundError relocating /usr/bin/grep: re_match: symbol not found\n\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --authorization-mode parameter to a value that includes Node. --authorization-mode=Node,RBAC 

### 1.2.9 - Ensure that the --authorization-mode argument includes RBAC (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --authorization-mode parameter to a value that includes RBAC, for example `--authorization-mode=Node,RBAC`. 

### 1.2.10 - Ensure that the admission control plugin EventRateLimit is set (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set the desired limits in a configuration file. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml and set the below parameters. --enable-admission-plugins=...,EventRateLimit,... --admission-control-config-file=<path/to/configuration/file> 

### 1.2.11 - Ensure that the admission control plugin AlwaysAdmit is not set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and either remove the --enable-admission-plugins parameter, or set it to a value that does not include AlwaysAdmit. 

### 1.2.12 - Ensure that the admission control plugin AlwaysPullImages is set (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not foundError loading shared library libpcre2-8.so.0: No such file or directory (needed by \n/usr/bin/grep)\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --enable-admission-plugins parameter to include AlwaysPullImages. --enable-admission-plugins=...,AlwaysPullImages,... 

### 1.2.13 - Ensure that the admission control plugin SecurityContextDeny is set if PodSecurityPolicy is not used (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not foundError relocating /usr/bin/grep: re_match: symbol not found\n\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not foundError relocating /usr/bin/grep: ...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --enable-admission-plugins parameter to include SecurityContextDeny, unless PodSecurityPolicy is already in place. --enable-admission-plugins=...,SecurityContextDeny,... 

### 1.2.14 - Ensure that the admission control plugin ServiceAccount is set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the documentation and create ServiceAccount objects as per your environment. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and ensure that the --disable-admission-plugins parameter is set to a value that does not include ServiceAccount. 

### 1.2.15 - Ensure that the admission control plugin NamespaceLifecycle is set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --disable-admission-plugins parameter to ensure it does not include NamespaceLifecycle. 

### 1.2.16 - Ensure that the admission control plugin NodeRestriction is set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and configure NodeRestriction plug-in on kubelets. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --enable-admission-plugins parameter to a value that includes NodeRestriction. --enable-admission-plugins=...,NodeRestriction,... 

### 1.2.17 - Ensure that the --secure-port argument is not set to 0 (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and either remove the --secure-port parameter or set it to a different (non-zero) desired port. 

### 1.2.18 - Ensure that the --profiling argument is set to false (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not foundError relocating /usr/bin/grep: re_match: symbol not found\n\nError relocating /usr/bin/grep...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the below parameter. --profiling=false 

### 1.2.19 - Ensure that the --audit-log-path argument is set (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --audit-log-path parameter to a suitable path and file where you would like audit logs to be written, for example, --audit-log-path=/var/log/apiserver/audit.log 

### 1.2.20 - Ensure that the --audit-log-maxage argument is set to 30 or as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --audit-log-maxage parameter to 30 or as an appropriate number of days, for example, --audit-log-maxage=30 

### 1.2.21 - Ensure that the --audit-log-maxbackup argument is set to 10 or as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --audit-log-maxbackup parameter to 10 or to an appropriate value. For example, --audit-log-maxbackup=10 

### 1.2.22 - Ensure that the --audit-log-maxsize argument is set to 100 or as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError loading shared lib...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --audit-log-maxsize parameter to an appropriate size in MB. For example, to set it as 100 MB, --audit-log-maxsize=100 

### 1.2.23 - Ensure that the --request-timeout argument is set as appropriate (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml and set the below parameter as appropriate and if needed. For example, --request-timeout=300s 

### 1.2.24 - Ensure that the --service-account-lookup argument is set to true (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the below parameter. --service-account-lookup=true Alternatively, you can delete the --service-account-lookup parameter from this file so that the default takes effect. 

### 1.2.25 - Ensure that the --service-account-key-file argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --service-account-key-file parameter to the public key file for service accounts. For example, --service-account-key-file=<filename> 

### 1.2.26 - Ensure that the --etcd-certfile and --etcd-keyfile arguments are set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set up the TLS connection between the apiserver and etcd. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the etcd certificate and key file parameters. --etcd-certfile=<path/to/client-certificate-file> --etcd-keyfile=<path/to/client-key-file> 

### 1.2.27 - Ensure that the --tls-cert-file and --tls-private-key-file arguments are set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set up the TLS connection on the apiserver. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the TLS certificate and private key file parameters. --tls-cert-file=<path/to/tls-certificate-file> --tls-private-key-file=<path/to/tls-key-file> 

### 1.2.28 - Ensure that the --client-ca-file argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by Error relocating /usr/bin/grep: re_match: symbol not found/usr/bin/grep)\n\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set up the TLS connection on the apiserver. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the client certificate authority file. --client-ca-file=<path/to/client-ca-file> 

### 1.2.29 - Ensure that the --etcd-cafile argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)/usr/bin/grep)\n\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and set up the TLS connection between the apiserver and etcd. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the etcd certificate authority file parameter. --etcd-cafile=<path/to/ca-file> 

### 1.2.30 - Ensure that the --encryption-provider-config argument is set as appropriate (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relo...
- **Remediation:** Follow the Kubernetes documentation and configure a EncryptionConfig file. Then, edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the --encryption-provider-config parameter to the path of that file. For example, --encryption-provider-config=</path/to/EncryptionConfig/File> 

### 1.2.31 - Ensure that encryption providers are appropriately configured (Manual)
- **Status:** WARN
- **Reason:** failed to run: "ENCRYPTION_PROVIDER_CONFIG=$(ps -ef | grep kube-apiserver | grep -- --encryption-provider-config | sed 's%.*encryption-provider-config[= ]\\([^ ]*\\).*%\\1%')\nif test -e $ENCRYPTION_PROVIDER_CONFIG; then grep -A1 'providers:' $ENCRYPTION_PROVIDER_CONFIG | tail -n1 | grep -o \"[A-Za-z]*\" | sed 's/^/provider=/'; fi", output: "Error loading shared library libproc2.so.0: No such file or directory (needed by /usr/bin/ps)\nError loading shared library libpcre2-8.so.0: No such file or...
- **Remediation:** Follow the Kubernetes documentation and configure a EncryptionConfig file. In this file, choose aescbc, kms or secretbox as the encryption provider. 

### 1.2.32 - Ensure that the API Server only makes use of Strong Cryptographic Ciphers (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml on the control plane node and set the below parameter. --tls-cipher-suites=TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384,TLS_CHACHA20_POLY1305_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384, TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305, TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,TLS_RSA_WITH_3DES_EDE_CBC_SHA,TLS_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_GCM_SHA256,TLS_RSA_WITH_AES_256_CBC_SHA,TLS_RSA_WITH_AES_256_GCM_SHA384 

## Section 1.3: Controller Manager
- **Pass:** 0
- **Fail:** 6
- **Warn:** 1
- **Info:** 0

### 1.3.1 - Ensure that the --terminated-pod-gc-threshold argument is set as appropriate (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not foundError loading shared library libpcre2-8.so.0: No such file or directory (needed by \n/usr/bin/grep)\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nE...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and set the --terminated-pod-gc-threshold to an appropriate threshold, for example, --terminated-pod-gc-threshold=10 

### 1.3.2 - Ensure that the --profiling argument is set to false (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)Error relocating /usr/bin/grep: re_match: symbol not found\n\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nE...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and set the below parameter. --profiling=false 

### 1.3.3 - Ensure that the --use-service-account-credentials argument is set to true (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)Error loading shared library libpcre2-8.so.0: No such file or directory (needed by \n/usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not foundError relocating /usr/bin/grep: re_match: symbol not found\n\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not foundError relocating /usr/b...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node to set the below parameter. --use-service-account-credentials=true 

### 1.3.4 - Ensure that the --service-account-private-key-file argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nE...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and set the --service-account-private-key-file parameter to the private key file for service accounts. --service-account-private-key-file=<filename> 

### 1.3.5 - Ensure that the --root-ca-file argument is set as appropriate (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocatin...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and set the --root-ca-file parameter to the certificate bundle file`. --root-ca-file=<path/to/file> 

### 1.3.6 - Ensure that the RotateKubeletServerCertificate argument is set to true (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by Error relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating ...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and set the --feature-gates parameter to include RotateKubeletServerCertificate=true. --feature-gates=RotateKubeletServerCertificate=true 

### 1.3.7 - Ensure that the --bind-address argument is set to 127.0.0.1 (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-controller-manager | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nE...
- **Remediation:** Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml on the control plane node and ensure the correct value for the --bind-address parameter 

## Section 1.4: Scheduler
- **Pass:** 0
- **Fail:** 2
- **Warn:** 0
- **Info:** 0

### 1.4.1 - Ensure that the --profiling argument is set to false (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-scheduler | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Edit the Scheduler pod specification file /etc/kubernetes/manifests/kube-scheduler.yaml file on the control plane node and set the below parameter. --profiling=false 

### 1.4.2 - Ensure that the --bind-address argument is set to 127.0.0.1 (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/ps -ef | grep kube-scheduler | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep: pcre2_compile_context_free_8: symbol not found\nError relocating /usr/bin/grep: pcre2_set_compile_extra_options_8: symbol not found\nError relocating /usr/bi...
- **Remediation:** Edit the Scheduler pod specification file /etc/kubernetes/manifests/kube-scheduler.yaml on the control plane node and ensure the correct value for the --bind-address parameter 


---

# Control: Etcd Node Configuration (2)
**Node Type:** etcd

## Section 2: Etcd Node Configuration
- **Pass:** 7
- **Fail:** 0
- **Warn:** 0
- **Info:** 0

### 2.1 - Ensure that the --cert-file and --key-file arguments are set as appropriate (Automated)
- **Status:** PASS
- **Remediation:** Follow the etcd service documentation and configure TLS encryption. Then, edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and set the below parameters. --cert-file=</path/to/ca-file> --key-file=</path/to/key-file> 

### 2.2 - Ensure that the --client-cert-auth argument is set to true (Automated)
- **Status:** PASS
- **Remediation:** Edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and set the below parameter. --client-cert-auth="true" 

### 2.3 - Ensure that the --auto-tls argument is not set to true (Automated)
- **Status:** PASS
- **Remediation:** Edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and either remove the --auto-tls parameter or set it to false.   --auto-tls=false 

### 2.4 - Ensure that the --peer-cert-file and --peer-key-file arguments are set as appropriate (Automated)
- **Status:** PASS
- **Remediation:** Follow the etcd service documentation and configure peer TLS encryption as appropriate for your etcd cluster. Then, edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and set the below parameters. --peer-client-file=</path/to/peer-cert-file> --peer-key-file=</path/to/peer-key-file> 

### 2.5 - Ensure that the --peer-client-cert-auth argument is set to true (Automated)
- **Status:** PASS
- **Remediation:** Edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and set the below parameter. --peer-client-cert-auth=true 

### 2.6 - Ensure that the --peer-auto-tls argument is not set to true (Automated)
- **Status:** PASS
- **Remediation:** Edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and either remove the --peer-auto-tls parameter or set it to false. --peer-auto-tls=false 

### 2.7 - Ensure that a unique Certificate Authority is used for etcd (Manual)
- **Status:** PASS
- **Remediation:** [Manual test] Follow the etcd documentation and create a dedicated certificate authority setup for the etcd service. Then, edit the etcd pod specification file /etc/kubernetes/manifests/etcd.yaml on the master node and set the below parameter. --trusted-ca-file=</path/to/ca-file> 


---

# Control: Control Plane Configuration (3)
**Node Type:** controlplane

## Section 3.1: Authentication and Authorization
- **Pass:** 0
- **Fail:** 0
- **Warn:** 1
- **Info:** 0

### 3.1.1 - Client certificate authentication should not be used for users (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Alternative mechanisms provided by Kubernetes such as the use of OIDC should be implemented in place of client certificates. 

## Section 3.2: Logging
- **Pass:** 0
- **Fail:** 0
- **Warn:** 2
- **Info:** 0

### 3.2.1 - Ensure that a minimal audit policy is created (Manual)
- **Status:** WARN
- **Reason:** failed to run: "/bin/ps -ef | grep kube-apiserver | grep -v grep", output: "Error loading shared library libpcre2-8.so.0: No such file or directory (needed by Error loading shared library libpcre2-8.so.0: No such file or directory (needed by /usr/bin/grep)/usr/bin/grep)\n\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: re_match: symbol not found\nError relocating /usr/bin/grep: pcre2_jit_stack_assign_8: symbol not found\nError relocating /usr/bin/grep...
- **Remediation:** Create an audit policy file for your cluster. 

### 3.2.2 - Ensure that the audit policy covers key security concerns (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Review the audit policy provided for the cluster and ensure that it covers at least the following areas, - Access to Secrets managed by the cluster. Care should be taken to only   log Metadata for requests to Secrets, ConfigMaps, and TokenReviews, in   order to avoid risk of logging sensitive data. - Modification of Pod and Deployment objects. - Use of `pods/exec`, `pods/portforward`, `pods/proxy` and `services/proxy`. For most requests, minimally logging at the Metadata level is recommended (the most basic level of logging). 


---

# Control: Worker Node Security Configuration (4)
**Node Type:** node

## Section 4.1: Worker Node Configuration Files
- **Pass:** 0
- **Fail:** 6
- **Warn:** 4
- **Info:** 0

### 4.1.1 - Ensure that the kubelet service file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/systemd/system/kubelet.service.d/10-kubeadm.conf; then stat -c permissions=%a /etc/systemd/system/kubelet.service.d/10-kubeadm.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocat...
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chmod 644 /etc/systemd/system/kubelet.service.d/10-kubeadm.conf 

### 4.1.2 - Ensure that the kubelet service file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c \"if test -e /etc/systemd/system/kubelet.service.d/10-kubeadm.conf; then stat -c %U:%G /etc/systemd/system/kubelet.service.d/10-kubeadm.conf; else echo \\\"File not found\\\"; fi\"", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symb...
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chown root:root /etc/systemd/system/kubelet.service.d/10-kubeadm.conf 

### 4.1.3 - If proxy kubeconfig file exists ensure permissions are set to 644 or more restrictive (Manual)
- **Status:** WARN
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chmod 644 /etc/kubernetes/proxy.conf 

### 4.1.4 - If proxy kubeconfig file exists ensure ownership is set to root:root (Manual)
- **Status:** WARN
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chown root:root /etc/kubernetes/proxy.conf 

### 4.1.5 - Ensure that the --kubeconfig kubelet.conf file permissions are set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/kubelet.conf; then stat -c permissions=%a /etc/kubernetes/kubelet.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not ...
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chmod 644 /etc/kubernetes/kubelet.conf 

### 4.1.6 - Ensure that the --kubeconfig kubelet.conf file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /etc/kubernetes/kubelet.conf; then stat -c %U:%G /etc/kubernetes/kubelet.conf; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not found\nEr...
- **Remediation:** Run the below command (based on the file location on your system) on the each worker node. For example, chown root:root /etc/kubernetes/kubelet.conf 

### 4.1.7 - Ensure that the certificate authorities file permissions are set to 644 or more restrictive (Manual)
- **Status:** WARN
- **Remediation:** Run the following command to modify the file permissions of the --client-ca-file chmod 644 <filename> 

### 4.1.8 - Ensure that the client certificate authorities file ownership is set to root:root (Manual)
- **Status:** WARN
- **Remediation:** Run the following command to modify the ownership of the --client-ca-file. chown root:root <filename> 

### 4.1.9 - Ensure that the kubelet --config configuration file has permissions set to 644 or more restrictive (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /var/lib/kubelet/config.yaml; then stat -c permissions=%a /var/lib/kubelet/config.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not ...
- **Remediation:** Run the following command (using the config file location identified in the Audit step) chmod 644 /var/lib/kubelet/config.yaml 

### 4.1.10 - Ensure that the kubelet --config configuration file ownership is set to root:root (Automated)
- **Status:** FAIL
- **Reason:** failed to run: "/bin/sh -c 'if test -e /var/lib/kubelet/config.yaml; then stat -c %U:%G /var/lib/kubelet/config.yaml; fi'", output: "Error loading shared library libselinux.so.1: No such file or directory (needed by /usr/bin/stat)\nError relocating /usr/bin/stat: fgetfilecon: symbol not found\nError relocating /usr/bin/stat: freecon: symbol not found\nError relocating /usr/bin/stat: canonicalize_file_name: symbol not found\nError relocating /usr/bin/stat: is_selinux_enabled: symbol not found\nEr...
- **Remediation:** Run the following command (using the config file location identified in the Audit step) chown root:root /var/lib/kubelet/config.yaml 

## Section 4.2: Kubelet
- **Pass:** 8
- **Fail:** 1
- **Warn:** 4
- **Info:** 0

### 4.2.1 - Ensure that the --anonymous-auth argument is set to false (Automated)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `authentication: anonymous: enabled` to `false`. If using executable arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_SYSTEM_PODS_ARGS variable. `--anonymous-auth=false` Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.2 - Ensure that the --authorization-mode argument is not set to AlwaysAllow (Automated)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `authorization.mode` to Webhook. If using executable arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_AUTHZ_ARGS variable. --authorization-mode=Webhook Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.3 - Ensure that the --client-ca-file argument is set as appropriate (Automated)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `authentication.x509.clientCAFile` to the location of the client CA file. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_AUTHZ_ARGS variable. --client-ca-file=<path/to/client-ca-file> Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.4 - Ensure that the --read-only-port argument is set to 0 (Manual)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `readOnlyPort` to 0. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_SYSTEM_PODS_ARGS variable. --read-only-port=0 Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.5 - Ensure that the --streaming-connection-idle-timeout argument is not set to 0 (Manual)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `streamingConnectionIdleTimeout` to a value other than 0. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_SYSTEM_PODS_ARGS variable. --streaming-connection-idle-timeout=5m Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.6 - Ensure that the --protect-kernel-defaults argument is set to true (Automated)
- **Status:** FAIL
- **Remediation:** If using a Kubelet config file, edit the file to set `protectKernelDefaults` to `true`. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_SYSTEM_PODS_ARGS variable. --protect-kernel-defaults=true Based on your system, restart the kubelet service. For example: systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.7 - Ensure that the --make-iptables-util-chains argument is set to true (Automated)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to set `makeIPTablesUtilChains` to `true`. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and remove the --make-iptables-util-chains argument from the KUBELET_SYSTEM_PODS_ARGS variable. Based on your system, restart the kubelet service. For example: systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.8 - Ensure that the --hostname-override argument is not set (Manual)
- **Status:** WARN
- **Remediation:** Edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and remove the --hostname-override argument from the KUBELET_SYSTEM_PODS_ARGS variable. Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.9 - Ensure that the --event-qps argument is set to 0 or a level which ensures appropriate event capture (Manual)
- **Status:** WARN
- **Remediation:** If using a Kubelet config file, edit the file to set `eventRecordQPS` to an appropriate level. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_SYSTEM_PODS_ARGS variable. Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.10 - Ensure that the --tls-cert-file and --tls-private-key-file arguments are set as appropriate (Manual)
- **Status:** WARN
- **Remediation:** If using a Kubelet config file, edit the file to set `tlsCertFile` to the location of the certificate file to use to identify this Kubelet, and `tlsPrivateKeyFile` to the location of the corresponding private key file. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameters in KUBELET_CERTIFICATE_ARGS variable. --tls-cert-file=<path/to/tls-certificate-file> --tls-private-key-file=<path/to/tls-key-file> Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.11 - Ensure that the --rotate-certificates argument is not set to false (Automated)
- **Status:** PASS
- **Remediation:** If using a Kubelet config file, edit the file to add the line `rotateCertificates` to `true` or remove it altogether to use the default value. If using command line arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and remove --rotate-certificates=false argument from the KUBELET_CERTIFICATE_ARGS variable. Based on your system, restart the kubelet service. For example, systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.12 - Verify that the RotateKubeletServerCertificate argument is set to true (Manual)
- **Status:** PASS
- **Remediation:** Edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the below parameter in KUBELET_CERTIFICATE_ARGS variable. --feature-gates=RotateKubeletServerCertificate=true Based on your system, restart the kubelet service. For example: systemctl daemon-reload systemctl restart kubelet.service 

### 4.2.13 - Ensure that the Kubelet only makes use of Strong Cryptographic Ciphers (Manual)
- **Status:** WARN
- **Remediation:** If using a Kubelet config file, edit the file to set `tlsCipherSuites` to TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_RSA_WITH_AES_256_GCM_SHA384,TLS_RSA_WITH_AES_128_GCM_SHA256 or to a subset of these values. If using executable arguments, edit the kubelet service file /etc/systemd/system/kubelet.service.d/10-kubeadm.conf on each worker node and set the --tls-cipher-suites parameter as follows, or to a subset of these values. --tls-cipher-suites=TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_RSA_WITH_AES_256_GCM_SHA384,TLS_RSA_WITH_AES_128_GCM_SHA256 Based on your system, restart the kubelet service. For example: systemctl daemon-reload systemctl restart kubelet.service 


---

# Control: Kubernetes Policies (5)
**Node Type:** policies

## Section 5.1: RBAC and Service Accounts
- **Pass:** 0
- **Fail:** 0
- **Warn:** 8
- **Info:** 0

### 5.1.1 - Ensure that the cluster-admin role is only used where required (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Identify all clusterrolebindings to the cluster-admin role. Check if they are used and if they need this role or if they could use a role with fewer privileges. Where possible, first bind users to a lower privileged role and then remove the clusterrolebinding to the cluster-admin role : kubectl delete clusterrolebinding [name] 

### 5.1.2 - Minimize access to secrets (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Where possible, remove get, list and watch access to Secret objects in the cluster. 

### 5.1.3 - Minimize wildcard use in Roles and ClusterRoles (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Where possible replace any use of wildcards in clusterroles and roles with specific objects or actions. 

### 5.1.4 - Minimize access to create pods (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Where possible, remove create access to pod objects in the cluster. 

### 5.1.5 - Ensure that default service accounts are not actively used. (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Create explicit service accounts wherever a Kubernetes workload requires specific access to the Kubernetes API server. Modify the configuration of each default service account to include this value automountServiceAccountToken: false 

### 5.1.6 - Ensure that Service Account Tokens are only mounted where necessary (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Modify the definition of pods and service accounts which do not need to mount service account tokens to disable it. 

### 5.1.7 - Avoid use of system:masters group (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Remove the system:masters group from all users in the cluster. 

### 5.1.8 - Limit use of the Bind, Impersonate and Escalate permissions in the Kubernetes cluster (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Where possible, remove the impersonate, bind and escalate rights from subjects. 

## Section 5.2: Pod Security Standards
- **Pass:** 0
- **Fail:** 0
- **Warn:** 13
- **Info:** 0

### 5.2.1 - Ensure that the cluster has at least one active policy control mechanism in place (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Ensure that either Pod Security Admission or an external policy control system is in place for every namespace which contains user workloads. 

### 5.2.2 - Minimize the admission of privileged containers (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of privileged containers. 

### 5.2.3 - Minimize the admission of containers wishing to share the host process ID namespace (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of `hostPID` containers. 

### 5.2.4 - Minimize the admission of containers wishing to share the host IPC namespace (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of `hostIPC` containers. 

### 5.2.5 - Minimize the admission of containers wishing to share the host network namespace (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of `hostNetwork` containers. 

### 5.2.6 - Minimize the admission of containers with allowPrivilegeEscalation (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of containers with `.spec.allowPrivilegeEscalation` set to `true`. 

### 5.2.7 - Minimize the admission of root containers (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Create a policy for each namespace in the cluster, ensuring that either `MustRunAsNonRoot` or `MustRunAs` with the range of UIDs not including 0, is set. 

### 5.2.8 - Minimize the admission of containers with the NET_RAW capability (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of containers with the `NET_RAW` capability. 

### 5.2.9 - Minimize the admission of containers with added capabilities (Automated)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Ensure that `allowedCapabilities` is not present in policies for the cluster unless it is set to an empty array. 

### 5.2.10 - Minimize the admission of containers with capabilities assigned (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Review the use of capabilites in applications running on your cluster. Where a namespace contains applications which do not require any Linux capabities to operate consider adding a PSP which forbids the admission of containers which do not drop all capabilities. 

### 5.2.11 - Minimize the admission of Windows HostProcess containers (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of containers that have `.securityContext.windowsOptions.hostProcess` set to `true`. 

### 5.2.12 - Minimize the admission of HostPath volumes (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of containers with `hostPath` volumes. 

### 5.2.13 - Minimize the admission of containers which use HostPorts (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Add policies to each namespace in the cluster which has user workloads to restrict the admission of containers which use `hostPort` sections. 

## Section 5.3: Network Policies and CNI
- **Pass:** 0
- **Fail:** 0
- **Warn:** 2
- **Info:** 0

### 5.3.1 - Ensure that the CNI in use supports NetworkPolicies (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** If the CNI plugin in use does not support network policies, consideration should be given to making use of a different plugin, or finding an alternate mechanism for restricting traffic in the Kubernetes cluster. 

### 5.3.2 - Ensure that all Namespaces have NetworkPolicies defined (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Follow the documentation and create NetworkPolicy objects as you need them. 

## Section 5.4: Secrets Management
- **Pass:** 0
- **Fail:** 0
- **Warn:** 2
- **Info:** 0

### 5.4.1 - Prefer using Secrets as files over Secrets as environment variables (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** If possible, rewrite application code to read Secrets from mounted secret files, rather than from environment variables. 

### 5.4.2 - Consider external secret storage (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Refer to the Secrets management options offered by your cloud provider or a third-party secrets management solution. 

## Section 5.5: Extensible Admission Control
- **Pass:** 0
- **Fail:** 0
- **Warn:** 1
- **Info:** 0

### 5.5.1 - Configure Image Provenance using ImagePolicyWebhook admission controller (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Follow the Kubernetes documentation and setup image provenance. 

## Section 5.7: General Policies
- **Pass:** 0
- **Fail:** 0
- **Warn:** 4
- **Info:** 0

### 5.7.1 - Create administrative boundaries between resources using namespaces (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Follow the documentation and create namespaces for objects in your deployment as you need them. 

### 5.7.2 - Ensure that the seccomp profile is set to docker/default in your Pod definitions (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Use `securityContext` to enable the docker/default seccomp profile in your pod definitions. An example is as below:   securityContext:     seccompProfile:       type: RuntimeDefault 

### 5.7.3 - Apply SecurityContext to your Pods and Containers (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Follow the Kubernetes documentation and apply SecurityContexts to your Pods. For a suggested list of SecurityContexts, you may refer to the CIS Security Benchmark for Docker Containers. 

### 5.7.4 - The default namespace should not be used (Manual)
- **Status:** WARN
- **Reason:** Test marked as a manual test
- **Remediation:** Ensure that namespaces are created to allow for appropriate segregation of Kubernetes resources and that all new resources are created in a specific namespace. 


---

# Summary
- **Total Passed:** 15
- **Total Failed:** 56
- **Total Warnings:** 54
- **Total Info:** 0
