# AutoVoice

The AutoVoice plugin voices users as they speak to mark them as 'recently active', devoicing them once they start idling.

## Configuration

AutoVoice has a few configuration options, they are found in the configuration documentation in the sidebar.

## Commands

- `devoiceme` - devoice yourself.

All following commands for AutoVoice are prefixed with 'autovoice', AutoVoice listens to the following options, and all of them require channel operator status:

- `autovoice on`: Enable autovoicing.
- `autovoice off`: Disable autovoicing.
- `autovoice status`: Reply with information about the current settings.
- `autovoice purge`: Purges the autovoice list, in case of something going wrong, this will remove all voiced user knowledge.
- `autovoice reset`: Resets the autovoice list, in case of something going wrong, this will remove all voiced user knowledge, and attempt to regain it.
- `autovoice debug`: Reply with a GitHub Gist of voiced user knowledge.

