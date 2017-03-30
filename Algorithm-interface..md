# Algorithm interface.

'''
    class Algorithm:
        def __init__(self):
            pass
    
        def fit(self, pd_frames_list, names_list):
            # Here must be some clever training
            #   algorithm according to historical data.
            # todo : something clever.
            pass
    
        def step(self, pd_frame_row_list, names_list, current_balance):

            # use_somehow_pd_frame_row_list = pd_frame_row_list
            # use_somehow_current_balance = current_balance

            # We'll use a dumb way to buy assets for example at each step.
            assets_to_buy = names_list
            counts_to_buy = np.ones(len(names_list))
    
            return [assets_to_buy, counts_to_buy]
'''

There are two essential methods we need:
1) 
    def fit(self, pd_frames_list, names_list)
This method is needed to train your algorithm and make it able to predict something.

@param pd_frames_list
is pandas dataframe in following format (just like Yahoo Finance provides us):
    #   ____________________________________________________________  
    #  | Date       | Open | High | Low | Close | Volume | Adj close| 
    #  | -----------|------|------|-----|-------|--------|----------| 
    #  | 2000-02-18 | 32.2 | 45.7 | ... |  ...  |  ....  |   ...    | 
    #  |------------|------|------|-----|-------|--------|----------| 
    #  | %Y-%m-%d   | ...  | ...  | ... |  ...  |  ....  |   ...    |

Each dataframe is representation of historical data of ONE asset. Names of assets we consider are provided by 'names_list' argument.

@param names_list
is the list of names of assets we are provided by 'pd_frames_list' argument respectively.
