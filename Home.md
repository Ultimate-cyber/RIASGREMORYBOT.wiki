Welcome to the RIASGREMORYBOT wiki!
            - name: Deploy Static Files to GCP Storage
  # You may pin to the exact commit or the version.
  # uses: bitovi/github-actions-gcp-bucket@b80cbadca19a68e2283caf5f9d85eaa4017f6362
  uses: bitovi/github-actions-gcp-bucket@first-release
  with:
    # Specifies if this action should checkout the code
    checkout: # optional, default is true
    # GCP Storage bucket to use. Defaults to `${org}-${repo}-{branch}-bucket`
    bucket_name: # optional
    # The name of the file(s) to upload to the bucket. Wildcards supported. Duplicate Files will be overwritten.
    file_name: 
    # GCP Service Account Key JSON set as GOOGLE_CREDENTIALS secret.
    gcp_access_key: 
    # `.env` file to be used with the app from Github secrets
    dot_env: # optional
    # `.env` file to be used with the app from Github variables
    ghv_env: # optional
    # Set to 'true' to Destroy the bucket and all child files.
    bucket_destroy: # optional, default is false
          