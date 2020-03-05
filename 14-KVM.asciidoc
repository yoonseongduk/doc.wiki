## virsh --connect   ## sample 
   # sudo virsh --connect qemu:///system 
   # sudo virsh --connect qemu:///system undefine vm10


## Nested KVM 
   
   # vi /etc/modprobe.d/kvm-nested.conf
   options kvm_intel nested=1
   options kvm_intel enable_shadow_vmcs=1
   options kvm_intel enable_apicv=1
   options kvm_intel ept=1

   # modprobe -r kvm_intel 
   # modprobe kvm_intel
   # cat /sys/module/kvm_intel/parameters/nested
   Y

   # cpu mode  를 host-passthrough or host-model 로 변경
   [root@localhost ~]# virsh edit test
   <domain type='kvm'>
     <name>test</name>
     <uuid>458241a2-cd87-46a8-bd48-92722459d92d</uuid>
     <memory unit='KiB'>8388608</memory>
     <currentMemory unit='KiB'>8388608</currentMemory>
   <중략>
     <cpu mode='host-passthrough'>        // 또는   <cpu mode='host-model'>
   <중략>

   # cpu 항목에 vmx 도는 svm 추가
   [root@localhost ~]# virsh edit test
   <domain type='kvm'>
     <name>test</name>
     <uuid>458241a2-cd87-46a8-bd48-92722459d92d</uuid>
     <memory unit='KiB'>8388608</memory>
     <currentMemory unit='KiB'>8388608</currentMemory>
   <중략>
     <cpu mode='custom' match='exact'>
       <feature policy='require' name='vmx'/>       // 추가
   <중략>
