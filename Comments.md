## List all comments of a proposal

Log in to the console:

```bash
heroku run rails console
```

List all comments:

```ruby
Comment.unscoped.where(proposal_id: <proposal_id>)
```

List all hidden comments:

```ruby
Comment.unscoped.where(proposal_id: <proposal_id>, hidden: true)
```