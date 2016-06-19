hi luoyetx, I get this example, and compile it with vs2013, but when the caff-ex run to here:

    if (share_from_root) {
      LOG(INFO) << "Sharing layer " << layer_param.name() << " from root net";
      layers_.push_back(root_net_->layers_[layer_id]);
      layers_[layer_id]->SetShared(true);
    } else {
      layers_.push_back(LayerRegistry<Dtype>::CreateLayer(layer_param));
    }
the share_from_root value is false, so it run to "layers_.push_back", then it will occur a error. 
when I step in this function, it will run to file "c:\Program Files (x86)\Microsoft Visual Studio 
12.0\VC\include\xtree", and step in this function:

	    size_type count(const key_type& _Keyval) const
		    {	// count all elements that match _Keyval
		        _Paircc _Ans = equal_range(_Keyval);
		        size_type _Num = 0;
		        _Distance(_Ans.first, _Ans.second, _Num);
	        	return (_Num);
	    	}
the _Ans not get right value from equal_range(...). I don't know how can I do next?

