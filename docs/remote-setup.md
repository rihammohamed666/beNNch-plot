# Remote systems setup

beNNch-plot reads run data from a **datadump** that usually lives on a remote system.
This page describes how to configure the SSH access to that system and how to tell beNNch-plot where the
datadump is located.
See {doc}`/concepts` for the meaning of the terms used here.

## SSH configuration

To configure a remote system, beNNch mostly relies on SSH's own configuration.

1. Make sure you have access to the remote system and you can establish an SSH connection.
2. Add all parameters and options required to establish a connection to your `.ssh/config`.
   If the file does not exist, just create it.

   Add a section for each target system, such as

   ```ini
   Host jureca
       Hostname jureca.fz-juelich.de
       User yourname42
       IdentityFile ~/.ssh/ed25519
       IdentitiesOnly yes
       ControlPath ~/.ssh/socket-%l-to-%r@%h:%p
       ControlMaster auto
   ```

3. Finally, test your connection.
   It should be possible to call `ssh` without any additional command line options:

   ```shell
   ssh jureca
   ```

If you need additional options, or a `JumpHost` setup, consult the SSH configuration manual by typing
`man ssh_config` ([ssh_config(7)]).
Add the required options to your `.ssh/config`.

[ssh_config(7)]: https://www.man7.org/linux/man-pages/man5/ssh_config.5.html

## Configure datadump access

For `bennch-plot` to access the UUID data files, add the source location to your `config.yaml`:

```yaml
source:
  host: hambach
  path: /projects/bennch-data/bennch-datadump/
```

`host` is the SSH host, as defined in your `.ssh/config` (see above).
`path` is the directory on that host that contains the run archives (`<uuid>.tgz` in this example).
Make sure the remote datadump is accessible before you continue.

See {doc}`/concepts` for how `config.yaml` is found and written, and
[Creating a plot](/user-guide/creating-a-plot.md#2-define-the-variables) for the variable definitions required for plotting.
