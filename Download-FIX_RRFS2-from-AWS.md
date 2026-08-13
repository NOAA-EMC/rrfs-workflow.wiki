### Introduction

In order to run the end-to-end MPAS and JEDI based rrfs-workflow (v2), besides cloning the code repository, we also need to stage a set of **fix files**, which is an integral part of the experimental RRFSv2 system.

The fix files refer to files which don't change from one cycle to another cycle. It contains both text files and binary files. 

For small text files (usually less than 1MB), we track them in the rrfs-workflow repo directly like other codes, scripts, configuration files. So users get those files along with the rrfs-workflow repo.

For binary files and large text files, we don't track them inside rrfs-workflow repo directly to avoid making the rrfs-workflow repo unnessarily huge . Binary files in RRFSv2 has accumulated to about several hundreds of Gigabytes and they cannot be tracked or diff'ed incrementally. Each update, even just 1 byte differences, will accumulate a whole new copy.

To deal with this situation, we gather binary files and large text files into a centralized location on each supported HPC platform and then link them into the target location inside the rrfs-workflow repo (under the `fix/` directory). This way, we only need to maintain one copy one each HPC and many users can use the fix files seamlessly, transparently. 

The fix files only remain "fix" between workflow cycles, they still evolve slowly during the whole Research to Operation development process. To ensure a full adherent to the fundamental GIT philosophy, we track the fix file changes inside the rrfs-workflow repo by documenting the linking changes and then a dedicated FIX_RRFS2 management team does extra work to track the binary files using the [`git-mega`](https://github.com/git-mega/git-mega) package based on SHA512 hash. More details can be found at this wiki page](https://github.com/NOAA-EMC/rrfs-workflow/wiki/fix-file-management-policy).


