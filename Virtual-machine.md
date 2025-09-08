📘 Documentation: Managing Virtual Machines in Azure

1. Sign in to Azure Portal

    1. Open a browser and go to https://portal.azure.com
    .

    2. Enter your Microsoft account email ID and password.

    Complete Multi-Factor Authentication (MFA) if required.

    Once signed in, you will land on the Azure Portal Home Page.

    

2. Create a Virtual Machine

    1. From the left-hand menu, click Resource groups and select an existing group (or create a new one).

    2. Click + Create → Search for Virtual Machine.

    3. Select Virtual Machine and click Create.

    4. On the Basics tab, enter the following details:

        Subscription: Choose your subscription.

        Resource group: Select a group (e.g., task).

        Virtual machine name: Provide a unique VM name (e.g., task-vm).

        Region: Select a deployment region (e.g., East US).

        Image: Choose an OS (e.g., Windows Server 2019, Ubuntu 20.04).

        Size: Select a VM size (e.g., Standard_B1s).

        Administrator account: Enter a username and password.

        Inbound port rules: Allow RDP (3389) for Windows or SSH (22) for Linux.

    5. Click Review + Create.

    6. After validation, click Create.

    Wait for deployment to finish, then click Go to Resource.



3. Create Tags

    1. In the VM’s Overview page, go to the Tags section.

    2. Click + Add to create a tag.

    3. Enter values such as:

    Name: Environment | Value: Development

    Name: Owner | Value: Rishitha

    4. Click Apply.
    👉 Tags are now assigned to your VM.



4. Validation Test

    1. Navigate to your Resource Group.

    2. Confirm the Virtual Machine and related resources (disk, NIC, public IP, etc.) are listed.

    3. Check if the tags are visible under the VM properties.

    4. Try accessing the VM:

        If Windows → Connect via RDP.

        If Linux → Connect via SSH.

    Ensure the VM is running properly.



5. Delete the Resources (Keep Resource Group)

    1. Go to your Resource Group (e.g., task).

    2. Select the Virtual Machine.

    3. Click Delete → Confirm by typing the VM name.

    4. Repeat the process for associated resources:

        Virtual Machine

        Disk

        Network Interface (NIC)

        Public IP address

        Network Security Group (NSG)

    Refresh the resource group → it should now show no resources, but the resource group remains intact.