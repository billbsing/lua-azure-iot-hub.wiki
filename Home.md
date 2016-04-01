Welcome to the lua-azure-iot-hub wiki!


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
