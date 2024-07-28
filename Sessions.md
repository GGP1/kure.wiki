The `session` command is, essentially, a wrapper of the `root` command and all its subcommands, with the difference that it doesn't exit after executing them. This makes sessions great for executing multiple commands passing the master password only **once**, as explained in [memory security](Memory-security), this is completely secure.

To start a session use `kure session`.

You can set a **timeout** using the [-t timeout] flag so it will **automatically close** the session once the time specified has passed.

> For more details, check out the [command's documentation](https://github.com/GGP1/kure/tree/master/docs/commands/session.md).

### Session commands

- **block**: block execution (requires to be manually unlocked).
- **exit|quit|Ctrl+C**: close the session.
- **pwd**: show current directory.
- **sleep**: sleep for x time.
- **timeout**: show time left.

### Demo

Here is a simple demo of how session works with some `file` commands.

![Session](https://user-images.githubusercontent.com/51374959/107715269-acd95b80-6cad-11eb-9a18-6b3f28e6fe22.gif)

### Implementation

Here's a simplified implementation of [session.go](/cmd/session/session.go):

```go
func runSession(cmd *cobra.Command, r io.Reader, opts *sessionOptions) {
	timeout := &timeout{
		t:     opts.timeout,
		start: time.Now(),
		timer: time.NewTimer(opts.timeout),
	}

	go startSession(cmd, r, opts.prefix, timeout)

	if timeout.t == 0 {
		timeout.timer.Stop()
	}

	<-timeout.timer.C
}

func startSession(cmd *cobra.Command, r io.Reader, prefix string, timeout *timeout) {
	reader := bufio.NewReader(r)
  	root := cmd.Root()

	for {
		fmt.Printf("%s ", prefix)

		text, _, err := reader.ReadLine()
		if err != nil {
			fmt.Fprintln(os.Stderr, err)
			continue
		}

		args := strings.Split(string(text), " ")

		if err := execute(root, args, timeout); err != nil {
			fmt.Fprintln(os.Stderr, err)
		}
	}
}
```