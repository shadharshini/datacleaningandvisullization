import org.kohsuke.github.GHRepository;
import org.kohsuke.github.GitHub;
import org.kohsuke.github.GitHubBuilder;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;

public class GitHubProjectUploader {

    // Configuration constants
    private static final String OAUTH_TOKEN = "YOUR_GITHUB_PERSONAL_ACCESS_TOKEN";
    private static final String REPO_NAME = "Data-Cleaning-Visualization-Project";
    private static final String REPO_DESCRIPTION = "Repository for raw dataset processing, cleaning, and visualization insights.";
    
    // File to upload details
    private static final String LOCAL_FILE_PATH = "path/to/your/local/script.py"; 
    private static final String GITHUB_FILE_PATH = "scripts/cleaning_and_visualization.py";
    private static final String COMMIT_MESSAGE = "Initial commit: Add data cleaning and visualization script";

    public static void main(String[] args) {
        try {
            // Initialize GitHub connection
            GitHub github = new GitHubBuilder().withOAuthToken(OAUTH_TOKEN).build();
            
            // Verify authentication
            String myself = github.getMyself().getLogin();
            System.out.println("Authenticated successfully as: " + myself);

            // Get or create the repository
            GHRepository repository = getOrCreateRepository(github, myself, REPO_NAME, REPO_DESCRIPTION);

            // Upload the project file
            uploadFileToRepository(repository, LOCAL_FILE_PATH, GITHUB_FILE_PATH, COMMIT_MESSAGE);

        } catch (IOException e) {
            System.err.println("An error occurred during the GitHub operation: " + e.getMessage());
            e.printStackTrace();
        }
    }

    /**
     * Retrieves an existing repository or creates a new one if it doesn't exist.
     */
    private static GHRepository getOrCreateRepository(GitHub github, String username, String repoName, String description) throws IOException {
        try {
            GHRepository repo = github.getRepository(username + "/" + repoName);
            System.out.println("Found existing repository: " + repoName);
            return repo;
        } catch (IOException e) {
            System.out.println("Repository not found. Creating a new repository: " + repoName);
            return github.createRepository(repoName)
                    .description(description)
                    .private_(false) // Set to true if you want a private repository
                    .create();
        }
    }

    /**
     * Reads a local file and uploads/commits it to the specified path in the GitHub repository.
     */
    private static void uploadFileToRepository(GHRepository repository, String localPath, String githubPath, String message) throws IOException {
        File file = new File(localPath);
        if (!file.exists()) {
            throw new IOException("Local file not found at path: " + localPath);
        }

        // Read file contents into bytes
        byte[] fileContent = Files.readAllBytes(file.toPath());

        System.out.println("Uploading file to GitHub path: " + githubPath + "...");
        
        // Create the file content on the target branch (defaults to main/master depending on account settings)
        repository.createContent()
                .path(githubPath)
                .content(fileContent)
                .message(message)
                .commit();

        System.out.println("File uploaded successfully. Project URL: " + repository.getHtmlUrl());
    }
}
