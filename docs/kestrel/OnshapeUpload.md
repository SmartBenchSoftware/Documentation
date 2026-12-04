# Onshape Upload

Once data has been extracted and prepared for upload, use Kestrel to migrate files to Onshape.
The second tab in the Kestrel desktop app, Onshape Upload, is used to upload extracted metadata and files into Onshape.
Kestrel reads the [runfile](Runfile.md) in order to determine which files to migrate to Onshape.

![Onshape Upload tab ready to migrate](images/upload-ready.png)

## Start the migration

Click **Start Migration**. Kestrel shows the progress of each document as it is uploaded.

![Migration in progress](images/upload-migrating.png)

## Review the results

When the migration finishes, Kestrel shows a summary of the documents uploaded, skipped and any errors.
Files are directly imported into your Onshape, and the records of those files are added to the Kestrel database.

![Migration Complete summary](images/upload-complete.png)

Check the [Kestrel Files database](KestrelPortal.md#files) for any uploaded files, and verify their correctness in Onshape.
