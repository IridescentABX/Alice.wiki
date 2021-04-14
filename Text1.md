<html>
    <head>
        <meta charset="utf-8">
        <link rel="shortcut icon" href="icon/campass.ico" type="image/x-icon">
        <title>标题</title>
    </head>
    <body>
        <h1 title="这是一个">Web</h1>
        <p>hh</p>
        <p>账号：<input type="text" title="账号"></p>
        <p>密码：<input type="password" title="密码"></p>
        <hr>
        <p><mark>高光,mark</mark></p>
        <p><s>中划线，s</s></p>
        <p><u>下划线，u</u></p>
        <p><ins>文件补充，下划线，不知道是啥</ins></p>
        <p><strong>加粗，strong</strong></p>
        <p><em>倾斜，em</em></p>
        <p><mark><s><u><ins><strong><em>究极缝合怪</em></strong></ins></u></s></mark></p>
        <a href="https://www.baidu.com/" target="_blank"><em>百度一下,可以缝合，超链接a,_blank，开新网页</em></a><br>
        <a href="https://www.baidu.com/" target="_self"><em>href后加网页地址，traget="_self"，当前网页</em></a>
        <hr>
        <a href="#id1">使用超链接跳转，跳到id1</a>
        <p id="id1">地址id1!!,若文章或网页过长，可以直接点击进行跳跃</p>
        <a href="2.html">跳转到本地2.html</a>
        <br>
        <img src="icon/campass.ico" alt="MDB Logo" width="200" height="200">
        <hr>
        <table>
            <tr>
                <th title="nice">表头将会加粗,且居中Firstname</th>
                <th>Lastname</th>
                <th>Age</th>
            </tr>
            <tr>
                <td>表行Jill</td>
                <td>Smith</td>
                <td>50</td>
            </tr>
            <tr>
                <td>表行Eve</td>
                <td>Jackson</td>
                <td>94</td>
            </tr>
        </table>
        <hr>
        <h3>无序列表</h3>
        <p>原点标记</p>
        <ul>
            <li>Coffee</li>
            <li>Tea</li>
            <li>Milk</li>
        </ul>
        <p>方块标记</p>
        <ul type="square">
            <li>Coffee</li>
            <li>Tea</li>
            <li>Milk</li>
        </ul>
        <hr>
        <h3>有序列表</h3>
        <ol>
            <li>Coffee</li>
            <li>Tea</li>
            <li>Milk</li>
        </ol>
        <ol type="a">
            <li>Coffee</li>
            <li>Tea</li>
            <li>Milk</li>
        </ol>
        <ol type="i">
            <li>Coffee</li>
            <li>Tea</li>
            <li>Milk</li>
        </ol>
        <hr>
        <form>
            <!-- 文本框，注意有 placeholder 提示符 -->
            用户名：<br>
            <input type="text" name="name" placeholder="请输入用户名"><br>
            <!-- 密码框 -->
            密码：<br>
            <input type="password" name="ps" placeholder="请输入密码"><br>
            年龄：<br>
            <!-- 数字输入框，注意 min 和 value 属性-->
            <input type="number" name="age" min="18" value="18"><br>
            <!-- 单选按钮, 注意 checked 属性 -->
            性别：<br>
            <input type="radio" name="gender" value="male" checked> 男<br>
            <input type="radio" name="gender" value="female"> 女<br>
            <input type="radio" name="gender" value="other"> 其它<br>
            <!-- 下拉列表，注意 selected 属性 -->
            党派：<br>
            <select name="party">
              <option value="D">民主党</option>
              <option value="R" selected>共和党</option>
              <option value="N">无党派</option>
            </select><br>
            <!-- 多选框 -->
            您有哪些交通工具：<br>
            <input type="checkbox" name="vehicle1" value="Bike"> 自行车<br>
            <input type="checkbox" name="vehicle2" value="Motocycle" checked> 摩托车<br>
            <input type="checkbox" name="vehicle3" value="Car"> 轿车<br>
            <input type="checkbox" name="vehicle4" value="Jet"> 飞机<br>
            <!-- 日期选择器 -->
            您的工作日期：<br>
            <input type="date"><br>
            <!-- 文件选择器 -->
            上传您的照片:<br>
            <input type="file" name="photo"><br>
            <!-- 文本输入区域，注意 rows 和 cols 属性 -->
            您的建议：<br>
            <textarea name="message" rows="5" cols="30">
              The cat was playing in the garden.
            </textarea><br><hr>
            <!-- 表单提交/重置按钮，将表单中的数据取消或传输给服务器端进行处理 -->
            <input type="submit" value="提 交">
            <input type="reset" value="重 置">
          </form>
        <p id="sky">蓝色的天空</p>
        <p id="forest">绿色的森林</p>
        </body>
</html>