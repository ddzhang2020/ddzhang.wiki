### JButton常用设置
1.对JButton大小的设置        
  button.setPreferredSize(new Dimension(30,30));      //（30，30） 是你要设置按钮的大小  
2.对JButton透明的设置       
  button.setContentAreaFilled(false);  
3.对JButton去掉按钮的边框的设置       
  button.setBorderPainted(false);  
4.对JButton添加图标呢的设置        
  ImageIcon image = new ImageIcon(icons[i])， //实例化一个图标对象      
  JButton button = new JButton(image);    //实例化按钮对象，并且设置按钮上显示图片      
  button.setIcon(new ImageIcon(getClass().getResource("qq.png")));      //qq.png是你要添加的图片   
5.让按钮随按钮上的图案变化       
  butten.setMargin(new Insets(0,0,0,0));  
6.设置凸起来的按钮，很多其他的swing也可用此方法      
  butten.setBorder(BorderFactory.createRaisedBevelBorder());   
7.设置凹起来的按钮，很多其他的swing也可用此方法        
  button.setBorder(BorderFactory.createLoweredBevelBorder());  
8.设置按钮的前景色和背景色       
  button .setFont(new java.awt.Font("华文行楷", 1, 15));        
  button.setBackground(Color.green);   
9.改变按钮的样式         
  UIManager.setLookAndFeel("com.sun.java.swing.plaf.windows.WindowsLookAndFeel");  