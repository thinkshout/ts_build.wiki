## Client
- Create account at mandrillapp.com.
- Create API key at mandrillapp.com/settings.
- Send API key to ThinkShout.

## Thinkshout
- Add mandrill and mailsystem modules.
- Add mandrill library.
- Enable mandrill.
- Configure Mandrill service in Drupal.
  - API Key
  - Text format
- Adjust settings at mandrillapp.com
  - Make sure sending options are consistent with Drupal's text format. https://mandrillapp.com/settings/sending-options
- Mailsystem settings in Drupal, configure to send some mails through Mandrill.
- Finish settings at mandrillapp.com/settings/sending-domains
  - Verify live domain.
  - Add [SPF and DKIM records](https://mandrill.zendesk.com/hc/en-us/articles/205582267-About-SPF-and-DKIM#set-up-spf-and-dkim-for-your-sending-domains) for sending domain.