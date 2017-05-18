## issue 1 can not import tensorlayer
> ImportError: libcusolver.so.8.0: cannot open shared object file: No such file or directory
 
sudo ldconfig /usr/local/cuda-8.0/lib64

## issue 2 can not save npz file when the vector shape is not regular
>tl.files.save_npz()

### Load and save sep network
    def save_sep_npz(save_list=[], name='model.npz', sess=None):

        save_list_var = []

        if sess:

            save_list_var = sess.run(save_list)

        else:

            try:

                for k, value in enumerate(save_list):

                    save_list_var.append(value.eval())

            except:

                print(" Fail to save model, Hint: pass the session into this function, save_npz(network.all_params, name='model.npz', sess=sess)")

        if type(save_list_var) == "list":

            count=0

            while count < save_list_var:

                np.savez(name+str[count], params=save_list_var[count])

                count+=1

        save_list_var = None

        del save_list_var

        print("[*] %s saved" % name)


    def load_sep_npz(path='', name='model.npz'):

        d=[]

        count=0

        while count <3:

            print count

    	    d.append(np.load(path+name+str(count)+".npz"))

            count+=1

        return d