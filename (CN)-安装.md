

## 添加Bamboo至服务器

Bamboo目前运行在作者的私人服务器上。

WIP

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
  <img src="https://github.com/k27dong/bamboo/assets/46537987/61a5e5af-a618-40d4-873f-077eb426fece" width="85%" height="85%" alt="play_demo"/>
</p>

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/92ed363e-a1d7-4c77-b1fc-8ff390fa4473" width="85%" height="85%" alt="play_demo"/>
</p>


#### 4. 填入`CLIENT_ID`和`TOKEN`

打开OAuth2页面，将`CLIENT ID`和`CLIENT SECRET`填入`.env`文件中的`CLIENT_ID`和`TOKEN`中。（请务必保证`CLIENT SECRET`不会泄露！）

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/85d307ee-fff4-421e-a132-fca5f29ce9e2" width="85%" height="85%" alt="play_demo"/>
</p>

#### 5. 填入`OWNER_ID`

打开Discord，点击头像，将个人ID填入`.env`文件中的`OWNER_ID`中。（需要开启开发者模式：Setting -> Advanced -> Developer Mode）

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/71cd72ff-a42a-4142-8095-95e199978bc3" width="45%" height="45%" alt="play_demo"/>
</p>

#### 6. 填入`DEV_GUILD` (可选)

如果你只想在一个特定的服务器中使用Bamboo，可以直接把这个服务器的ID填入配置文件，这样一会部署命令时会快一点。这一步也需要开启开发者模式，

右键你的服务器头像，复制你的服务器ID填入`.env`文件中的`DEV_GUILD`中。

#### 7. 填入`REAL_IP`

网易云API需要一个IP地址，这样才能正确的处理版权问题。将你需要的IP地址填入`.env`文件中的`REAL_IP`中。

#### 8. 检查配置文件 （小结）

到这一步，一个正确填写的`.env`文件应该是这样的

```env
TOKEN=LOreM1ipSuM2MOLor3SIT.AMeT
CLIENT_ID=12345678987654321
DEV_GUILD=2345678765432
OWNER_ID=2147483647
REAL_IP=221.192.199.49
```

#### 9. 部署指令

部署指令分为两种，一种是全局部署，一种是服务器部署。全局部署可以把指令部署到所有服务器，服务器部署只能部署到一个服务器。根据Discord的规定，全局部署需要等待一段时间才会生效，而服务器指令则可以立即生效。因此如果只有一个服务器，我推荐直接使用服务器部署。

或者更有效的一个方法是，先用服务器部署，让指令先出现在服务器里，然后再用全局部署，这样就可以以后在其他服务器中使用指令了。

##### 9.1 服务器部署

```bash
# 需要先在.env中填入DEV_GUILD
node src/util/deploy_local.js
```

##### 9.2 全局部署

```bash
node src/util/deploy_global.js
```

#### 10. 运行机器人

终于到这一步了！说实话，这一步是最简单的。

```bash
pnpm start
```

----

写到这里，突然发现步骤实在不少，未来我会把这个过程简化一下，添加一个脚本或者一个CLI工具，让这个过程更加简单。

感谢你的支持！如果在过程中遇到了任何问题，欢迎加入我们的[Discord服务器](https://discord.gg/Ueb557m73Y)。或者可以直接给我发邮件，我会每天查看的！


