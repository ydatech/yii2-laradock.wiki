1. Download or Clone this repo to your local machine in you working directory
```
git clone https://github.com/ydatech/yii2-laradock.git
```
2. Create .env file (you can copy from env-example)
```
cd yii2-laradock
cp env-example .env
```
3. run `docker-compose up -d nginx mysql`
4. run `docker-compose ps` to see running containers, make sure that nginx mysql and workspace are up.
5. enter workspace container `docker-compose exec --u=laradock workspace bash`
6. You can now install Yii2 Framework under `/var/www` in workspace container.
7. run `composer create-project --prefer-dist --stability=dev yiisoft/yii2-app-basic basic`
8. run `cd basic`
9. run `yii` or `yii_test` you should see yii2 console command.
10. Dont forget to create nginx server configuration for example : `yii2-laradock/nginx/sites/basic.conf`.
11. See the sample conf from `yii2-laradock/nginx/sites/app.conf.example`, you can use this configuration and change the root and servername to: 
```
    server_name basic.dev;
    root /var/www/basic/web;
```
12. Add basic.dev to you hosts file. it depends on your os (macOS is in `/etc/hosts`, windows is in `c:\windows\system32\drivers\etc\hosts`)