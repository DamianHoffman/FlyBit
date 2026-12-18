<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo.png" alt="FlyBit logo" width="160">
  </picture>
</p>

<h1 align="center">FlyBit</h1>

<p align="center">
  Plan, write and check your email and SMS marketing automations.<br>
  Free and open source. Works inside Claude.
</p>

## What is FlyBit?

FlyBit helps small businesses and startups set up marketing automations. These are the emails and text messages (SMS) that go out on their own, such as a welcome message to a new subscriber.

You tell Claude about your business. FlyBit gives you a ready plan, the message texts and a checklist. Then you copy them into the email or SMS tool you already use.

**FlyBit does not send anything.** It prepares and checks your messages. You stay in control.

## What you can do with it

- **Build an automation:** welcome emails, a reminder for forgotten shopping carts, a thank-you and review request, a message to win back old customers, or a follow-up for new leads.
- **Check your text messages:** see if an SMS is too long, what it will cost and how to make it shorter.
- **Check your messages against a rules checklist:** consent, unsubscribe and honest wording. It covers the EU, Poland and the United States, plus health messages in Poland.
- **Test two versions of a message:** plan the test, then read the results in plain words.

## Get started

You need a paid Claude plan (Pro, Max, Team or Enterprise).

1. Download `flybit-plugin.zip` from the [latest release](../../releases/latest).
2. In Claude, open **Settings > Capabilities** and turn on "Code execution and file creation". Then go to **Customize > Plugins > Add > Upload plugin** and choose the file you downloaded.
3. Start a chat and ask for what you need.

## Things to try

- "Help me set up a welcome email series for my online shop."
- "Check this SMS and tell me if it is too long: *paste your text here*"
- "I want to win back customers who have not bought for 6 months. Email and SMS."

## Good to know

- FlyBit gives you drafts and checklists. It is **not legal advice**. Before you send marketing messages, check the rules in your country or ask a professional.
- Do not paste customers' personal data into the chat.
- FlyBit is a new project (version 0.2.0) and has been tried in Claude chat. If something does not work, please [tell us](../../issues).

<details>
<summary>Using Claude Code?</summary>

Download the same file and run `claude --plugin-dir ./flybit-plugin.zip`. You need Claude Code 2.1.128 or later and Python 3. The commands are `/flybit:new-automation`, `/flybit:sms-check`, `/flybit:compliance-review` and `/flybit:ab-test`.

</details>

## Help make it better

You can add a new automation, the rules for another country, or a fix. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

MIT, see [LICENSE](LICENSE). FlyBit is an independent open-source project. It is not affiliated with or endorsed by Anthropic.

## Po polsku

FlyBit to darmowa wtyczka do Claude, która pomaga małym firmom i startupom zaplanować, napisać i sprawdzić automatyczne e-maile i SMS-y. Niczego nie wysyła: dostajesz gotowy plan, który wklejasz do swojego narzędzia. Instalacja: pobierz plik z zakładki Releases, w Claude włącz „Code execution and file creation" w Settings > Capabilities, a potem Customize > Plugins > Add > Upload plugin. To nie jest porada prawna.
