# 1 开始之前

## 1.1 硬件

- 至少一个Beaglebone Black，最好是Beaglebone Black Wireless；
- 一台可以作为服务器的电脑；
- 一个检波器。

## 1.2 软件

在以下描述中，服务器（或者Server）指代搭载Window或者Linux系统的个人电脑，客户端（或者Client）指代Beaglebone Black。

### 服务器部分

- 安装了**Python3**，以及numpy, matplotlib, pymongo等库。最好直接安装Anaconda。我们的环境中Python版本为3.6.1，Anaconda版本为4.4.0 (64-bit)；
- 安装了MongoDB。我们的MongoDB Shell版本为4.0.3；
- 能够连接到互联网（主要是为了同步时间），最好能够开启无线热点，方便客户端和服务器连接到一个无线局域网；
- 具备图形接口，可以通过matplotlib绘制以及显示图表。

### 客户端部分

- 安装了**Python2** 。

# 2 准备工作

## 2.1 接线

放大器上的Vout、Vin、 Gnd、Gnd分别接到Beaglebone的对应端口。

![放大器](https://images.gitee.com/uploads/images/2019/0102/112922_5eef32f7_1602036.jpeg "放大器.jpg")
![接线图](https://images.gitee.com/uploads/images/2019/0102/113041_f5d4c005_1602036.jpeg "接线图.jpg")

## 2.2 连接网络

- 首先将Beaglebone通过USB连接线接入具有图形界面的电脑（可以是服务器，也可以是另外的电脑，图形界面的作用是方便控制）。第一次连接需要安装驱动，并且为了保证驱动安装成功，通常需要关闭**驱动程序强制签名**。之后即可以在这一台电脑上通过PuTTY和地址`192.168.7.2`来控制Beaglebone。
- 通过WinSCP将文件**client.py**和**client.conf**拷贝到客户端某一目录下。
- 使用任意设备开启WiFi，使用PuTTY登陆Beaglebone，使用以下代码连接到该WiFi热点。之后可以输入`ifconfig`可以查看网络连接状态。

```bash
sudo connmanctl
tether wifi disable
enable wifi
scan wifi
services
(屏幕将显示所有可用Wi-Fi信息)
agent on
connect <WIFI信息> （注意：WIFI的ID信息，非名字，输入这句后会提示你输密码）
<输入WIFI密码>
quit
```

- 将服务器连接到同一个WiFi热点，记录下其IP地址。打开客户端上的**client.conf**，将host对应的地址改为你自己的服务器的IP地址。

注意：如果没有无线网卡，可以通过USB接口让Beaglebone连接到主机所在的网络，按照 https://www.digikey.com/en/maker/blogs/how-to-connect-a-beaglebone-black-to-the-internet-using-usb 操作。这个时候，**client.conf**里面的host地址应该是`192.168.7.1`。连接到互联网一般是必要的，因为客户端一部分代码需要安装另外的库来执行。

- **server**文件夹应该拷贝到作为服务器的电脑上。

# 3 采集数据

首先需要保证服务器上的MongoDB正在运行，在命令行中执行`mongo`可以打开MongoDB Shell并查看其状态。

在**server.py**主函数部分的相关代码为：

```python
client = MongoClient()
db = client.beaglebone
collection = db.volts_4
```

beaglebone是数据库名称，可以自定义修改，不过在程序的所有地方都应该保持一致；volts_4是采集电压数据的collection的名称，同样可以修改。获取到的电压数据格式应该是

```json
{
    "time":[timedata],
    "volt":[voltdata]
}
```

其中timedata是表示UTC时间的浮点数，单位是秒；voltdata是电压值，通常为0~3的浮点数。

我们的数据集分为两部分，一部分是持续的原始数据，在**server.py**运行起来之后就不断地将数据写道mongoDB中；令一部分是标签数据，每一条标签数据包含**起始时间**、**终止时间**和**标签**三个值，采集完所有数据之后，我们按照标签数据的起止时间到原始数据中去找对应时间区间的数据，然后根据这些数据来绘图。原始数据通常命名为**volts_x**，而标签数据通常命名为**tags_x**

采集数据的步骤为：

- 同步服务器的时间，如果是Windows系统的话可以打开系统时间，然后立即更新Internet时间；同步客户端的时间，在保证客户端连入互联网的情况下，执行：

```bash
ntpdate 119.28.206.193
```

- 修改**server.py**中数据库和collection的名称，如 **mydatabase** 和 **myvolts** ，然后执行这个文件（用python3来执行 ）：

```
db = client.mydatabase
collection = db.myvolts
```

- 修改**tagger.py**中的数据库和collection的名称，如 **mydatabase** 和 **mytags** ，然后执行这个文件，能打开一个记录标签数据的界面：

```python
db = client.mydatabase
collection = db.mytags
```

- 在客户端通过`python2 client.py`执行**client.py**文件。
- 在服务器端的tagger程序（之前执行的tagger.py程序）上修改标签数据，比如**test**, 记录一段时间后停止，应该能看到记录成功的提示。
- 打开服务器端的plot.py，修改最后一行然后执行：

```python
plot_from_db(action='test',db='mydatabase',tag_collection='mytags',volt_collection='myvolts')
```