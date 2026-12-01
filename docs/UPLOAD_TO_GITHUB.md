# GitHub 发布与运行

项目已发布到 [hyperMoss/coustomer-service-ontology-lab](https://github.com/hyperMoss/coustomer-service-ontology-lab)，默认分支为 `main`。

本地使用：

```bash
git clone https://github.com/hyperMoss/coustomer-service-ontology-lab.git
cd coustomer-service-ontology-lab
npm test
npm run demo
npm run serve
```

浏览器访问 http://127.0.0.1:4173 。

如需发布静态课程站点，前往 Settings → Pages，将 Build and deployment → Source 设置为 **GitHub Actions**。然后重新运行 `GitHub Pages` workflow。该设置需要仓库所有者在 GitHub 完成。

项目仅供教学，不接入真实客户、订单或退款服务。
