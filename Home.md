Welcome to the lua-azure-iot-hub wiki!

# Simple example in using the lua library to send and receive messages via Azure Iot Hub

'''
	local luaazureiothub = require 'luaazureiothub'

	local processRead = function(message)
	  print("received a message:")
	  print(message)
	  return luaazureiothub.messageReceive.ACCEPTED
	end

	local processSendConfirmation = function(status, message)
	  -- called when the message has been sent or has an error
	  if status == luaazureiothub.messageSend.OK then
		print('RX message ack')
	  else
		print('RX message error:' .. status)
	  end
	  print(message)
	end

	local connectionString = 'HostName=hostname.azure-devices.net;DeviceId=deviceId;SharedAccessKey=????'
	local iothub, errorMessage = luaazureiothub.connect(connectionString, 'amqp', processRead, processSendConfirmation)
'''

For more information see the  [manual](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/billbsing/lua-azure-iot-hub/manual.html)
