# Commands

A "command" is a special argument changes the context of a parser.
When a command is encountered, the parser begins using the parse tree
associated with that command as a new context until it completes.
Commands are usually used as a way to invoke different modes of
functionality for a single program. For example, `git` supports
various commands like `commit` or `pull`.

Suppose we are creating a basic version control system similar to
`git`. Our program will have several runtime modes for doing
operations like `commit` or `pull`. Here is how we might define a
parser that recognizes the corresponding commands (for the full code,
see `doc/VersionControl.hs`):

```haskell
data Mode
  = CommitMode CommitSettings
  | PullMode PullSettings
  -- ... and probably other modes too
  deriving (Show)

parseMode :: UnixParser Mode
parseMode = cmd_commit <|> cmd_pull
  where
    cmd_commit =
      command ["commit"]
      "Make a new commit"
      $ CommitMode <$> parseCommitSettings
    cmd_pull =
      command ["pull"]
      "Download remote changes"
      $ PullMode <$> parsePullSettings
```
