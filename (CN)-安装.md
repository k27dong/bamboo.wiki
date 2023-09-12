

## 添加Bamboo至服务器

Bamboo目前运行在作者的私人服务器上。

WIP

### 快速安装

[添加至服务器](https://discord.com/api/oauth2/authorize?client_id=899025207161929768&permissions=8&scope=bot%20applications.commands)

### 部署自己的机器人

> **Note**
> 这部分可能需要你有一些编程基础。

1. 克隆代码到本地，安装依赖

```bash
# Clone this repo
git clone git@github.com:k27dong/bamboo.git

# Install dependencies
cd bamboo && pnpm install
```

2. 创建配置文件

创建一个名为`.env`的文件，内容如下（具体值请参考下一步）：

```env
TOKEN=
CLIENT_ID=
DEV_GUILD=
OWNER_ID=
REAL_IP=
```

3. 登录[Discord Developer Portal](https://discord.com/developers)，注册一个新的机器人。

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/61a5e5af-a618-40d4-873f-077eb426fece" width="85%" height="85%" alt="play_demo"/>
</p>

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/92ed363e-a1d7-4c77-b1fc-8ff390fa4473" width="85%" height="85%" alt="play_demo"/>
</p>


4. 打开OAuth2页面，将`CLIENT ID`和`CLIENT SECRET`填入`.env`文件中的`CLIENT_ID`和`TOKEN`中。（请务必保证`CLIENT SECRET`不会泄露！）

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/85d307ee-fff4-421e-a132-fca5f29ce9e2" width="85%" height="85%" alt="play_demo"/>
</p>

5. 打开Discord，点击头像，将个人ID填入`.env`文件中的`OWNER_ID`中。（需要开启开发者模式：Setting -> Advanced -> Developer Mode）

<p align="center">
  <img src="https://github.com/k27dong/bamboo/assets/46537987/71cd72ff-a42a-4142-8095-95e199978bc3" width="45%" height="45%" alt="play_demo"/>
</p>

6. 复制你的服务器ID填入`.env`文件中的`DEV_GUILD`中。

