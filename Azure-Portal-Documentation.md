📘 Azure Portal Documentation
1. Sign in to Azure Portal

    1. Open your browser and go to https://portal.azure.com
    .

    2. Enter your Microsoft account email ID and password.

    If prompted, verify with MFA (Multi-Factor Authentication).

    3. After login, you will be redirected to the Azure Portal Home Page.


2. Deploying a Virtual Machine

From the left-hand menu, select Resource groups → choose or create a resource group.

    Click Create a resource → Search for Virtual Machine.

    Click Create.

    Fill in the Basics tab:

    1. Subscription: Select your Azure subscription.

    2. Resource group: Choose the resource group (e.g., task).

    3. Virtual machine name: Enter a name (e.g., task-vm).

    4. Region: Choose a region (e.g., East US 2).

    5. Image: Select OS (e.g., Windows Server 2019 / Ubuntu 20.04).

    6. Size: Choose VM size (e.g., Standard_B1s).

    7. Administrator account: Enter username and password.

    8. Inbound port rules: Select Allow RDP (3389) for Windows or Allow SSH (22) for Linux.

Click Review + Create → then click Create.

Wait until deployment finishes → then click Go to Resource.


3. Creating a Delete Lock

    1. Open your VM resource in the Azure portal.

    2. In the left menu, select Locks (under Settings).

    3. Click + Add.

    4. Enter details:

       Lock name: DeleteLock

       Lock type: Delete

    5. Click OK.
👉 Now, the VM cannot be deleted until the lock is removed.


4. Creating a Read-Only Lock

    1. In the same Locks section, click + Add again.

    2. Enter details:

       Lock name: ReadOnlyLock

       Lock type: Read-only

    3. Click OK.
👉 Now, the VM cannot be modified or deleted.


5. Deleting the Locks

    1. Go to your VM → Locks.

    2. Select the lock you want to remove (DeleteLock or ReadOnlyLock).

    3. Click Delete.

    4. Confirm deletion.


6. Validation Test

    .Try deleting the VM with a lock applied → It will fail, showing an error message.

    .After removing the lock → Try again → This time, the operation will succeed.


7. Deleting the Virtual Machine

    1. Go to your VM resource.

    2. Click Delete at the top.

    3. Confirm the deletion by typing the VM name.

Wait for the process to complete.
👉 The VM and its associated resources will be deleted.