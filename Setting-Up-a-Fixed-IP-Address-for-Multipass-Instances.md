# Setting Up a Fixed IP Address for Multipass Instances

In this tutorial, I'll show you how to quickly configure a fixed IP address for your Multipass instances. Whether you want to assign a fixed IP to an existing instance or configure it during the creation of a new instance, I've got you covered!

## Prerequisites

Before we begin, ensure that you have Multipass installed on your system. You can follow the official Multipass documentation for installation instructions.

## 1. Assigning a Fixed IP Address to an Existing Instance

To assign a fixed IP address to an existing Multipass instance, follow these steps:

1. List the running instances using the command `multipass list`. Make a note of the instance name for which you want to configure a fixed IP.

2. Stop the Multipass instance with the command `multipass stop <instance_name>`, replacing `<instance_name>` with the name of your instance.

3. Check if a fixed IP address is already configured for the instance using the command `multipass info <instance_name>`. Note the currently assigned IP address.

4. To assign a fixed IP address, run the following command:

   ```console
   multipass set <instance_name> static.eth0=<ip_address>/<subnet_mask>
   ```

   Replace `<instance_name>` with the name of your instance, and `<ip_address>` and `<subnet_mask>` with the desired IP address and subnet mask.

5. Start the Multipass instance again with the command `multipass start <instance_name>`.

After following these steps, your Multipass instance should have a fixed IP address assigned to the `eth0` interface. You can verify the details of the instance using the command `multipass info <instance_name>` to ensure that the IP address has been correctly configured.

## 2. Configuring a Fixed IP Address During Instance Creation

If you want to configure a fixed IP address during the creation of a new Multipass instance, follow these steps:

1. Use the `multipass launch` command to create a new instance with the desired image and specifications, and add the `--network` flag to specify the network configuration. For example:

   ```console
   multipass launch --name my-instance --network=bridge:br0 --cloud-init cloud-init.yaml
   ```

   Replace `my-instance` with the desired name for your instance, `bridge:br0` with the network bridge configuration you want to use, and `cloud-init.yaml` with the path to your cloud-init file.

2. In your cloud-init file (`cloud-init.yaml`), add the following network configuration:

   ```yaml
   #cloud-config
   network:
     version: 2
     ethernets:
       eth0:
         addresses:
           - <ip_address>/<subnet_mask>
         gateway4: <gateway_ip>
         nameservers:
           addresses: [<dns_server_ip>]
   ```

   Replace `<ip_address>`, `<subnet_mask>`, `<gateway_ip>`, and `<dns_server_ip>` with the desired values for your network configuration.

3. Save the cloud-init file and run the `multipass launch` command again with the `--cloud-init` flag pointing to your updated cloud-init file:

   ```console
   multipass launch --name my-instance --network=bridge:br0 --cloud-init cloud-init.yaml
   ```

   This will create a new instance with the specified fixed IP address and network configuration.

By following these steps, you can either assign a fixed IP address to an existing Multipass instance or configure it during the creation of a new instance. Enjoy your fixed IP address-enabled Multipass instances!

Remember to adjust the commands and configurations according to your specific needs and network environment.