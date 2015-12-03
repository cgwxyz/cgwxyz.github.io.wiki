##paramiko usage
paramiko是用python语言写的一个模块,遵循SSH2协议,支持以加密和认证的方式,进行远程服务器的连接，我们可以通过脚本简化繁琐的远程登录，切换目录，操作文件。尤其实在有很多太服务器需要处理



	#!/usr/bin/env python
	# -*- coding: utf-8 -*-
	import paramiko

	config = {	    
    	'server_ip': '192.168.1.2',
    	'server_user' :'root',
    	'server_passwd': 'www',
    	'server_port':22,
    	'key_path':'E:/ssh/kp-0bmx7hx8'
	}

	class SSHandler:
	    def __init__(self,config):
	        self._ssh = 0
	        self._config = config
	        self.connect()
	
	    def connect(self):
	        self._ssh = paramiko.SSHClient()
	        self._ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
	        #self._ssh.connect(self._config['server_ip'], self._config['server_port'],self._config['server_user'], self._config['server_passwd'])
	        key=paramiko.RSAKey.from_private_key_file(self._config['key_path'])
	        self._ssh.load_system_host_keys()
	        self._ssh.connect(self._config['server_ip'], self._config['server_port'],self._config['server_user'],pkey=key)
	
	
	    def disconnect(self):
	        self._ssh.close()
	
	    def exec_cmd(self,command):
	      stdin, stdout, stderr = self._ssh.exec_command(command)
	      err = stderr.readline()
	      out = stdout.readline()
	
	      if "" != err:
	        print "command: " + command + " exec failed!\nERROR :" + err
	        return true, err
	      else:
	        print "command: " + command + " exec success."+out
	
	
	#FTPClient 
	class SSFtpHandler:
	    def __init__(self,config):
	        self._ssh = 0
	        self._config = config
	        self.connect()
	
	    def disconnect(self):
	        self._ssh.close()
	
	    def connect(self):
	        self._ssh = paramiko.Transport((self._config['server_ip'], self._config['server_port']))
	        key=paramiko.RSAKey.from_private_key_file(self._config['key_path'])
	        self._ssh.connect(username=self._config['server_user'],pkey=key)
	
	    def win_to_linux(self, localpath, remotepath):
	      sftp = paramiko.SFTPClient.from_transport(self._ssh)
	      sftp.put(localpath,remotepath,confirm=True)	      
	      file_stats  =  sftp.stat(remotepath)
	      print  file_stats.st_size
	      
	
	    def linux_to_win(localpath, remotepath):
	      sftp = paramiko.SFTPClient.from_transport(self._ssh)
	      sftp.get(remotepath, localpath)
	      	
	def main():
	    #~ client = SSHandler(config)
	    #~ client.exec_cmd('whoami')
	    #~ client.disconnect()
	
	    client = SSFtpHandler(config)
	    client.win_to_linux('D:\\htdocs\\dev\\class\\other\\regg.py','/data/www/default/reggx.py')
	    client.disconnect()
	
	if __name__ == "__main__":
	    main()
	
