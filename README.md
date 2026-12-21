# ✋ haze-approval

[🇹🇷 Türkçe](docs/README.tr.md)

Asks for your approval before an AI agent runs an action.

> 🚧 **In progress: there is no code here yet.** A first version already runs in our own setup; we are turning it into
> something you can install.

## Is it for you?

- You give an AI agent access to your mail, files or shop
- Your team wants a person to confirm the risky steps
- You want to know later who approved what

## What it will look like

```text
Delete 14 files from "Old invoices"?
[ Approve ]   [ Reject ]        expires in 5 min
```

This is how it looks in our own assistant today: it asked before installing an update, and the card was approved.
The screen is not part of this project.

![An approved card in Turkish that lists exactly which parts will be updated, from which version to which](docs/images/approved-card.png)

## How it will behave

- Shows the exact action, not a summary of it.
- An approved action runs once, even after a double click.
- If the action changes after you saw it, your approval no longer counts.

Built with: Python, React

The code and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

## License

[Apache License 2.0](LICENSE)

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
