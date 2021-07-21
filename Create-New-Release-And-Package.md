## Publish Package with Gradle to GitHub Packages
   
For more information see the GitHub [page](https://docs.github.com/en/actions/guides/publishing-java-packages-with-gradle#publishing-packages-to-github-packages) about publishing to GitHub packages.  

0. Create a publication token in GitHub. You need a GitHub token to publish packages to GitHub.
    1. Go to your profile settings
    2. Developer settings
    3. Personal access tokens
    4. Generate new token
    5. Note: TAPAS publication token
    6.  Check 
      - [x] repo
      - [x] workflow
      - [x] write:packages
   
1. Set environment variables in your system: 
   Windows: I am not sure with Variables you have to set exactly to the token value. 
   - GITHUB_USER -> your username
   - GITHUB_TOKEN -> your GitHub secret token
   
2. Set version number in build.gradle.kts near the top of the file like  
`project.version = "1.0.1"`

3. Set same version number in TAPAS.doxyfile like
   `PROJECT_NUMBER = 1.0.1`

4. Commit your current changes including the changes in the version number from above. 

5. Tag the current commit with the release version. For example 
`1.0.1`
   
6. Publish the jar files to TAPAs GitHub packages with 
`gradlew.bat publish`
    This creates the jars (normal and fat) and publishes them to [GitHub](https://github.com/orgs/DLR-VF/packages?repo_name=TAPAS).
   
7. Create the new Javadoc with the new version number and code and push it to the TAPAS GitHub page. For detailed information see the wiki page [Create Javadoc](https://github.com/DLR-VF/TAPAS/wiki/Create-Javadoc).

