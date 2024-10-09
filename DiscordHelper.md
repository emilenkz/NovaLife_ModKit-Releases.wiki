## Introduction
DiscordHelper permet d'interagir plus facilement avec votre serveur discord grâce aux webhooks.

## Getting Started
Nous allons commencer par déclarer une propriété de type ${\color{LimeGreen}\normalsize{\textsf{DiscordWebhookClient}}}$ 
Cette propriété doit stocker l'un de vos webhooks dans le cas où vous souhaiteriez que votre plugin puisse envoyer des messages dans certains canaux. 

```c#
using Life;

namespace MyPlugin
{
    public class DiscordPlugin : ModKit.ModKit
    {
         public static DiscordWebhookClient WebhookClient = new DiscordWebhookClient("url_de_votre__webhook");
    }
}
```

### Envoyer un message dans un canal
Lorsque vous avez votre webhook, vous pouvez utiliser la méthode asynchrone ${\color{NavyBlue}\normalsize{\textsf{SendMsg(DiscordWebhookClient webhookClient, string msg)}}}$ pour envoyer un message dans votre canal discord.

```c#
public async void votreFonction()
{
    await DiscordHelper.SendMsg(DiscordPlugin.WebhookClient, $"votre message");
}
```