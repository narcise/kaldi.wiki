Welcome to the kaldi wiki!    if (len(data)<=1 and len(bytes_read)==0):
                s.shutdown(socket.SHUT_RD)
                data = s.recv(BUFFER_SIZE)
                txt = data.decode("utf-8")
                print('======= txt_e:', txt)
                s.close()
                break
        k += 1
