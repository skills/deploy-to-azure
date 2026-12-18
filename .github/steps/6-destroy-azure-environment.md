<!--
  <<< Author notes: Step 6 >>>
  Start this step by acknowledging the previous step.
  Define terms and link to docs.github.com.
-->

## Step 6: Production deployment

_Nice work! :sparkle:_

Great work, you've done it! You should be able to see your container image in the **Packages** section of your account on the main repository page. You can get the deployment URL in the Actions log, just like the staging URL.

### The cloud environment

Throughout the course you've spun up resources that, if left unattended, could incur billing or consume your free minutes from the cloud provider. Once you have verified your application in production, let's tear down those environments so that you can keep your minutes for more learning!

### :keyboard: Activity 1: Destroy any running resources so you don't incur charges

1. Create and apply the `destroy environment` label to your merged `production-deployment-workflow` pull request. If you have already closed the tab with your pull request, you can open it again by clicking **Pull requests** and then clicking the **Closed** filter to view merged pull requests.

Now that you've applied the proper label, let's wait for the GitHub Actions workflow to complete. When it's finished, you can confirm that your environment has been destroyed by visiting your app's URL, or by logging into the Azure portal to see it is not running.

2. Clean up the credentials you created for this course. The label only deletes the Azure resource group, so these are still active:
   - Delete the `GitHub-Actions` app registration and its service principal. It still has the Contributor role on your whole subscription:
     ```shell
     az ad app delete --id <clientId from AZURE_CREDENTIALS>
     ```
   - [Delete the personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#deleting-a-personal-access-token) you stored as `CR_PAT`.
   - In this repository, go to **Settings > Secrets and variables > Actions** and delete `AZURE_CREDENTIALS`, `AZURE_SUBSCRIPTION_ID` and `CR_PAT`.

3. Wait about 20 seconds then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.
