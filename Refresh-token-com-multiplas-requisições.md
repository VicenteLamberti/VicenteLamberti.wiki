import { recuperarAutenticacao } from './RecuperarAutenticacao';
import { URL_NOT_FOUND, URL_LOGIN } from '../routes/Url'
import axios from 'axios'

const GetDadosService = axios.create({
    headers: {
        
        "Accept-Language": localStorage.getItem('i18nextLng')

    },
})


let isRefreshing = false;
let failedQueue = [];

const processQueue = (error, token = null) => {
  
  failedQueue.forEach(prom => {
    if (error) {
      prom.reject(error);
    } else {
      prom.resolve(token);
    }
  })
  
  failedQueue = [];
}

GetDadosService.interceptors.request.use(
    
    req => {
        console.log(`${req.url}`)
        
          req.headers.Authorization = recuperarAutenticacao();
        
        console.log(req.headers.Authorization)
        return req;
    },
    erro => { return Promise.reject(erro) }
);

GetDadosService.interceptors.response.use(
    res => { return res; },
    erro => {
      const originalReq = erro.config;
        console.log(originalReq)
        const status = erro.response.status
        console.log(status)
        if (status == 401 && !originalReq._retry) {
          if(isRefreshing){
            return new Promise((resolve, reject) =>{
              failedQueue.push({resolve, reject})
              }).then(token => {
                console.log(token)
                originalReq.headers['Authorization'] = 'Bearer ' + token;
              return GetDadosService(originalReq);
              }).catch(err => {
              return Promise.reject(err);
              })
          }

          originalReq._retry = true;
          isRefreshing = true;
            console.log('oiiiiii')
            let localstorage_user = JSON.parse(localStorage.getItem('tokenRefresh'));
            console.log(localstorage_user)

            return new Promise((resolve,reject)=>{
              axios.post(URL_LOGIN + "/refresh/" + localstorage_user).then(resp => {
                console.log('alteradoss')
                console.log(resp)
                localStorage.setItem('token', JSON.stringify(resp.data[0]));
                localStorage.setItem('tokenRefresh', JSON.stringify(resp.data[1].token));
                console.log('alteradoss')
                originalReq.headers['Authorization'] = recuperarAutenticacao();
                processQueue(null,recuperarAutenticacao())
                 resolve(GetDadosService(originalReq))
              })
                  .catch(err=>{
                    processQueue(err, null);
                    reject(err);
                  })
                  .finally(()=>{isRefreshing = false})
            }) 

            
            



        }
        
        return Promise.resolve(erro)

    }
)



export default GetDadosService;