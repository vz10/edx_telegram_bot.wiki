==Add git repo and install requirements==
 sudo -Hu edxapp bash
 cd /edx/app/edxapp/edx-platform/
 git clone https://github.com/vz10/edx_telegram_bot.git
 . ../edxapp_env
 pip install -e edx_telegram_bot

==Change /edx/app/edxapp/edx-platform/lms/envs/common.py==

'''Override default url with new endpoints:'''
 ROOT_URLCONF = 'edx_telegram_bot.edx_telegram_bot.urls'

'''Add telegram bot to installed application list'''
 INSTALLED_APPS = { ... 'edx_telegram_bot.edx_telegram_bot', ... }

'''Override default student profile template'''
 MAKO_TEMPLATES['main'] = ['/edx/app/edxapp/edx-platform/edx_telegram_bot/edx_telegram_bot/templates/lms'] + \
              MAKO_TEMPLATES['main']


In `cms/envs/common.py` :

- override default course page template 
    ```
    ...
    
    MAKO_TEMPLATES['main'] = ['/edx/app/edxapp/edx-platform/edx_telegram_bot/edx_telegram_bot/templates/cms'] + \
                             MAKO_TEMPLATES['main']
    ...
    ```
'''

Add bot settings (to the end of /edx/app/edxapp/edx-platform/lms/envs/common.py) (https://core.telegram.org/bots#3-how-do-i-create-a-bot)'''

 #token - bot token recieved by BotFather bot.
 #bot_name - your bot username
 
 TELEGRAM_BOT = {
   'token': '181061228:AAHQc2_t-5NzauiskyXF_N9w606CYPtaYTE',
   'bot_name': "RaccoonGangUniBot",
   'course_bot_token': '187925341:AAFTaWDWkTDjFPOJLlA1ArRiK-Sviypx8QM'
 }

'''Make migrations:'''
 ./manage.py lms migrate edx_telegram_bot --settings=aws

'''Run manualy'''
 ./manage.py lms start_bot --settings=aws

==Add telegram bot to supervisor==
 sudo mkdir /edx/app/edx_telegram_bot
'''Create /edx/app/edx_telegram_bot/edx_telegram_bot.sh'''
 #!/bin/bash
 source /edx/app/edxapp/edxapp_env
 cd /edx/app/edxapp/edx-platform
 ./manage.py lms start_bot --settings=aws

'''Change owner'''
 sudo chown edxapp:www-data -R /edx/app/edx_telegram_bot


'''Create /edx/app/supervisor/conf.available.d/edx_telegram_bot.conf'''
 [program:edx_telegram_bot]
 command=/edx/app/edx_telegram_bot/edx_telegram_bot.sh
 priority=999
 user=www-data
 stdout_logfile=/edx/var/log/supervisor/%(program_name)s-stdout.log
 stderr_logfile=/edx/var/log/supervisor/%(program_name)s-stderr.log
 killasgroup=true
 stopasgroup=true
 stopsignal=QUIT

'''Change owner'''
 sudo chown supervisor:www-data /edx/app/supervisor/conf.available.d/edx_telegram_bot.conf
'''Add permissions'''
 sudo chmod +x /edx/app/edx_telegram_bot/edx_telegram_bot.sh
'''Create symlink'''
 sudo ln -s /edx/app/supervisor/conf.available.d/edx_telegram_bot.conf /edx/app/supervisor/conf.d/edx_telegram_bot.conf
'''Manage supervisor'''
 /edx/bin/supervisorctl status edx_telegram_bot:
 /edx/bin/supervisorctl restart edx_telegram_bot: