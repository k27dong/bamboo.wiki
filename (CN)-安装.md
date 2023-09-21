## 添加Bamboo至服务器

### 快速安装

[添加至服务器](https://discord.com/api/oauth2/authorize?client_id=899025207161929768&permissions=8&scope=bot%20applications.commands)

### 部署自己的机器人

这部分可能需要你有一些编程基础。我们需要把代码下载到本地，填写一个配置文件，先运行一个部署指令，然后再运行机器人。在这个过程中，我们会用到一些工具，比如命令行，`git`，`node`，`pnpm`等等。

步骤或许很多，但是其实每一步的内容都很简单，我会尽量详细的解释每一步。让我们开始吧！

#### 1.克隆代码到本地，安装依赖。

```bash
# 克隆代码到本地
git clone git@github.com:k27dong/bamboo.git

# 安装依赖
cd bamboo && pnpm install
```

#### 2. 创建配置文件

将代码中准备好的`.env.example`文件重命名为`.env`。

```bash
# .env

# Bot secrets
TOKEN=
CLIENT_ID=

# Owner information
DEV_GUILD=
OWNER_ID=

# IP address of your server
REAL_IP=

# Optional: support server & channel id
SUPPORT_SERVER_ID=
SUPPORT_CHANNEL_ID=
```

#### 3. 注册一个新的机器人

登录[Discord Developer Portal](https://discord.com/developers)，点击`New Application`，输入机器人名称，点击`Create`。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/61a5e5af-a618-40d4-873f-077eb426fece" width="85%" height="85%" alt="register_1"/>
</p>

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/92ed363e-a1d7-4c77-b1fc-8ff390fa4473" width="85%" height="85%" alt="register_2"/>
</p>

#### 4. 填入`TOKEN`

打开Bot页面，将`TOKEN`填入`.env`中。（这个`TOKEN`可以看作是整个机器人的密码，请不要泄露给任何人）

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/155c1384-782f-44a1-bb60-9ab1d30fc9c9" width="85%" height="85%" alt="token"/>
</p>

#### 5. 填入`CLIENT_ID`

打开OAuth2页面，将`CLIENT ID`填入`.env`中。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/73ad591c-13db-4e5e-ad07-27e020a0db96" width="85%" height="85%" alt="client_id"/>
</p>

#### 6. 填入`OWNER_ID`

打开Discord，点击头像，将个人ID填入`.env`文件中的`OWNER_ID`中。（需要开启开发者模式：Setting -> Advanced -> Developer Mode）

某些特殊指令只有机器人的所有者才能使用（比如`/sudo`）。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/71cd72ff-a42a-4142-8095-95e199978bc3" width="45%" height="45%" alt="play_demo"/>
</p>

#### 7. 填入`DEV_GUILD` (可选)

如果你只想在一个特定的服务器中使用Bamboo，可以直接把这个服务器的ID填入配置文件，这样一会部署命令时会快一点。这一步也需要开启开发者模式，

右键你的服务器头像，复制你的服务器ID填入`.env`文件中的`DEV_GUILD`中。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/846ecc34-8f08-4064-a4e4-2efb2be044aa" width="45%" height="45%" alt="guild"/>
</p>

#### 8. 填入`REAL_IP`

网易云API需要一个IP地址，这样才能正确的处理版权问题。将你需要的IP地址填入`.env`文件中的`REAL_IP`中。

#### 9. 检查配置文件 （小结）

到这一步，我们检查一下`.env`文件，看看是否填写正确，它大概应该是这个样子：

```bash
# .env

TOKEN=LOreM1ipSuM2MOLor3SIT.AMeT
CLIENT_ID=123123123123123123

DEV_GUILD=123123123123123123
OWNER_ID=123123123123123123

REAL_IP=221.192.199.49
```

#### 10. 将机器人添加到服务器

到了这一步，`.env`文件已经准备好了，机器人也可以跑起来了，但是我们还需要把机器人添加到服务器中。这就需要我们在Portal中生成一个链接，这个链接可以用来把机器人添加到你的服务器中。

前往OAuth2页面的URL Generator，勾选Scope中的`bot`和`application.commands`，将Bot Permissions设置为Administrator，然后点击下方的Copy就可以了。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/d21c9df0-0a8a-4875-bda2-5af3b3f5d83f" width="85%" height="85%" alt="url_gen"/>
</p>

打开这个链接就可以邀请机器人至服务器，注意因为机器人本身需要管理员权限，邀请这个机器人的用户也需要在相应的服务器中拥有管理员权限。

#### 11. 部署指令

如果现在把机器人跑起来的话，你会发现机器人账户上线了，但是服务器中没有出现任何指令。这是因为相应的指令还没有被部署到机器人上。

部署指令分为两种，一种是全局部署，一种是服务器部署。全局部署可以把指令部署到所有服务器，服务器部署只能部署到一个服务器（听起来相当绕，但是目前Discord只允许我们这样做😮‍💨）。根据Discord的规定，全局部署需要等待一段时间才会生效，而服务器指令则可以立即生效。因此如果只有一个服务器，我推荐直接使用服务器部署。

或者更有效的一个方法是，先用服务器部署，让指令先出现在服务器里，然后再用全局部署，这样就可以以后在其他服务器中使用指令了。

##### 11.1 服务器部署

```bash
# 需要先在.env中填入DEV_GUILD

pnpm run deploy:dev
```

##### 11.2 全局部署

```bash
pnpm run deploy:prod
```

#### 12. 运行机器人

终于到这一步了！说实话，这一步是最简单的。

```bash
pnpm start
```

----

写到这里，突然发现步骤实在不少，未来我会把这个过程简化一下，添加一个脚本或者一个CLI工具，让这个过程更加简单。

感谢你的支持！如果在过程中遇到了任何问题，欢迎加入我们的[Discord服务器](https://discord.gg/Ueb557m73Y)。或者可以直接给我发邮件，我会每天查看的！


