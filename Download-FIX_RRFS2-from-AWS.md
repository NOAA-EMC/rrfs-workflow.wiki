### Download FIX_RRFS2 from AWS and Integrate with rrfs-workflow (v2)
#### 1. Make sure `awscli` is available
If `awscli` is not available, users can follow [this user guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) to install it.

Here is an example to install `awscli v2` on a HPC:
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
./aws/install -i $HOME/aws-cli  -b $HOME/bin
```
#### 2. Download FIX_RRFS2
```
mkdir FIX_RRFS2
cd FIX_RRFS2
aws s3 sync s3://noaa-gsl-experimental-pds/fix_rrfs2/v2.1.4-3.4/main  ./   --no-sign-request
```
Users usually need to generate their own bump localization files for 3DEnVar or hybrid 3DEnVar based on the MPI layout appropriate to their HPC environment. [This wiki page]()
Some precomputed bump localization files (


### Under the hood

To run the end-to-end MPAS- and JEDI-based RRFS workflow (v2), in addition to cloning the code repository, users need to stage a set of **fix files**, which are an integral part of the experimental RRFSv2 system.

Fix files are files that do not change from one workflow cycle to another. They include both text and binary files.

For small text files (usually less than 1MB), we track them in the rrfs-workflow repository directly, just like source codes, scripts, configuration files, etc. Therefore, users automatically obtain these files when they clone the rrfs-workflow repository.

Binary files and large text files, however, are not tracked directly in the rrfs-workflow repository in order to avoid making the repository unnecessarily large. The binary fix files used by RRFSv2 have accumulated to several hundred gigabytes and cannot be efficiently tracked or diffed incrementally by Git. Even a one-byte change to a binary file would require Git to store another complete copy of that file.

To address this issue, binary files and large text files are maintained in a centralized location on each supported HPC platform and linked to the appropriate locations within the rrfs-workflow repository (under the `fix/` directory). This approach allows us to maintain only one copy of the large fix files on each HPC system while enabling many users to access them seamlessly and transparently.

Although these files remain "fixed" between workflow cycles, they still evolve gradually throughout the Research-to-Operations (R2O) development process. To adhere as closely as possible to the fundamental Git philosophy of tracking and reproducing changes, we track changes to the fix-file links within the rrfs-workflow repository. In addition, a dedicated FIX_RRFS2 management team maintains the corresponding binary files using the [`git-mega`](https://github.com/git-mega/git-mega) package based on SHA512 hashes. More details about this process can be found at [this wiki page](https://github.com/NOAA-EMC/rrfs-workflow/wiki/fix-file-management-policy).

