## Sessions

The session command is, essentially, a wrapper of the **root** command and all its subcommands, but it doesn't exit after executing them. This makes sessions great for executing multiple commands passing the master password only **once**, as explained in [Memory security](Memory-security), this is completely secure.

Here's a simplified implementation of [session.go](https://github.com/GGP1/kure/tree/master/cmd/session/session.go):

```go
func runSession(cmd *cobra.Command) error {
          ...

    scanner := bufio.NewScanner(os.Stdin)
    go startSession(cmd, scanner)

    if timeout == 0 {
      block := make(chan struct{})
      <-block
    }

    <-time.After(timeout)
    return nil
}

func startSession(cmd *cobra.Command, scanner *bufio.Scanner) {
  for {
      scanner.Scan()
      args := strings.Split(scanner.Text(), " ")
    
          ...

      r := cmd.Root()
      r.SetArgs(args[:])
      if err := r.Execute(); err != nil {
        fmt.Fprintln(os.Stderr, err)
      }
  }
}
```

To start a session use `kure session`.

You can set a **timeout** using the [-t timeout] flag so it will **automatically close** the session once the time specified has passed. [Command documentation](https://github.com/GGP1/kure/tree/master/docs/commands/session.md).
