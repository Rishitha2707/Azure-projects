📘 Documentation: Working with Azure Policy – Allowed Locations


1. Sign in to Azure Portal

    1. Open a browser and go to https://portal.azure.com

    2. Enter your Microsoft account email ID and password.

    3. Complete Multi-Factor Authentication (MFA) if required.

Once signed in, you will land on the Azure Portal Home Page.



2. Create an Allowed Locations Policy Assignment

The Allowed Locations policy ensures that resources can only be created in specific Azure regions.

    1. In the left-hand menu, search for and select Policy.

    2. In the Authoring section, click Assignments.

    3. Click + Assign policy.

    4. Fill in the details:

        a. Scope: Choose the subscription or a specific resource group.

        b. Policy definition: Click ... → Search for Allowed locations → Select it.

        c. Assignment name: Enter a descriptive name (e.g., Allowed-Locations-Policy).

        d. Parameters: Select the list of allowed regions (e.g., East US, West Europe).

    5. Click Review + Create.

Finally, click Create.
👉 The policy is now assigned.



3. Test the Allowed Locations Policy Assignment

    1. Try creating a new resource (e.g., Virtual Machine or Storage Account).

    2. In the Region field, select a location not included in the allowed list.

        Example: If only East US is allowed, try Central US.

    3. Attempt to create the resource.

        The deployment will fail with a compliance error:
        “The location 'Central US' is not allowed by policy.”

    4. Try again by selecting an allowed location (e.g., East US).

        This deployment will succeed.

✅ This confirms the Allowed Locations policy is working.



4. Delete the Resources

    1. Go to the Resource Group used for testing.

    2. Select the resources created during the test (e.g., Virtual Machine, Storage Account).

    3. Click Delete → Confirm by typing the resource name.

    4. Verify that the resource group now contains no resources (but the group itself can remain).

(Optional) If the policy assignment is no longer needed:

Go to Policy → Assignments → Select your policy → Click Delete assignment.