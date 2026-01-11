# [EN]

This plugin is designed to transfer animations from the [BDEngine](https://bdengine.app/) website to your server without installing DataPacks in your world. All you need is to download a DataPack of your animation or model and put zip archive of you datapack in the "datapacks" folder.

## Commands

- /datapackmodels **spawn** <model_anim_name> <instance_name> - spawn animation in the world
- /datapackmodels **save** <instance_name> <false/true> - save animation after server restart/reload or not
- /datapackmodels **reset** <instance_name> - reset animation scheduler. Set model to default position with out animation
- /datapackmodels **kill** <instance_name> - kill model with scheduler
- /datapackmodels **anim** <instance_name> <loop/start/stop> - animation cotroller. Have 3 subcommand: loop, start and stop. Loop - start animation loop. Start - play animation once. Stop - force stop animation on the current animation frame.
- /datapackmodels **reload** - reload all models in world and models in file. **Recommended** to use after edit models in folder

### permissions
- datapackmodels.use - /datapackmodels
- datapackmodels.kill - /datapackmodels kill
- datapackmodels.reload - /datapackmodels reload
- datapackmodels.reset - /datapackmodels reset
- datapackmodels.save - /datapackmodels save
- datapackmodels.spawn - /datapackmodels spawn
- datapackmodels.anim - /datapackmodels anim

# Important

The Plugin is only under development. If a bug is found, report it. Any ideas are appreciated.

# [RU]

Этот плагин предназначен для переноса ваших моделей/анимаций с сайта [BDEngine](https://bdengine.app/) прямо в ваш сервер без установки датапака. Всё что вам надо - скачать вашу анимацию/модель в виде датапака и положить архив в папку "datapacks" в папке плагина.

## Команды

- /datapackmodels **spawn** <model_anim_name> <instance_name> - Спавнит анимацю в мире с именем "instance_name"
- /datapackmodels **save** <instance_name> <false/true> - Сохранять объект анимации при перезапуске сервера или нет
- /datapackmodels **reset** <instance_name> - Сборс анимации. Установить модель в начальное положение
- /datapackmodels **kill** <instance_name> - уничтожить модель и её контроллер
- /datapackmodels **anim** <instance_name> <loop/start/stop> - Контроль анимации. Имеет 3 подкоманды: loop, start and stop. Loop - Запустить анимацию в цикле. Start - проиграет анимацию разово. Stop - Остановит анимацию на текущем кадре.
- /datapackmodels **reload** - Перезагрузит все модели в мире и в папке. **РЕКОМЕНДУЕТСЯ** использовать при добавлении/изменении датапаков в папке.

### permissions
- datapackmodels.use - /datapackmodels
- datapackmodels.kill - /datapackmodels kill
- datapackmodels.reload - /datapackmodels reload
- datapackmodels.reset - /datapackmodels reset
- datapackmodels.save - /datapackmodels save
- datapackmodels.spawn - /datapackmodels spawn
- datapackmodels.anim - /datapackmodels anim

# Важно

Плагин находится на стадии разработки. В случае нахождения ошибок - сообщите. Любые идеи приветствуются!
