The build number is a string that is being generated while CI build step and consists of `${{ github.run_id }}.${{ github.run_number }}`.
To check if a reported bug is still present, you can refer to the build number of the frontend app. To find the build number, scroll to the bottom of the website on the desktop version to see the footer.

The first part of a build number is a GitHub run ID
<img width="272" alt="Screen Shot 2023-02-16 at 1 00 05 AM" src="https://user-images.githubusercontent.com/8498865/219265709-e2586308-ad9d-41f4-8de4-dfa0f53fa4b0.png">

it corresponds to GitHub Actions run identifier
<img width="1135" alt="Screen Shot 2023-02-16 at 1 00 22 AM" src="https://user-images.githubusercontent.com/8498865/219265833-339e7a35-5aa8-48d6-8eb9-33a989ebf89b.png">

The number following the dot is a GitHub Actions run number, which is incremented with each new run. It just indicates the number of runs that have taken place. It is needed to see how old is your app build without reference to GitHub Actions section which is not available for everyone.