# API 对接规范文档

## 1. 项目概述

本项目是一个量化策略研究平台，包含以下核心模块：
- **connectors**: 第三方 API 对接模块
- **research**: 策略研究与分析模块（如 lead-lag 分析）
- **strategies**: 策略实现与回测模块
- **data**: 数据采集与存储模块
- **utils**: 通用工具模块

## 2. 项目结构规范

```
strategy_study/
├── config/
│   ├── __init__.py
│   ├── settings.py          # 全局配置
│   └── api_keys.env         # API 密钥（不提交到 git）
├── connectors/              # API 连接器模块
│   ├── __init__.py
│   ├── base.py              # 基础连接器抽象类
│   ├── binance/
│   │   ├── __init__.py
│   │   ├── future.py        # Binance Future 连接器
│   │   └── utils.py
│   └── polymarket/
│       ├── __init__.py
│       ├── events.py        # Polymarket 事件合约连接器
│       └── utils.py
├── data/                    # 数据模块
│   ├── __init__.py
│   ├── collectors/          # 数据采集器
│   │   ├── __init__.py
│   │   ├── liquidation.py   # 强平数据采集
│   │   └── market_data.py   # 市场数据采集
│   ├── storage/             # 数据存储
│   │   ├── __init__.py
│   │   ├── database.py      # 数据库操作
│   │   └── cache.py         # 缓存管理
│   └── models/              # 数据模型
│       ├── __init__.py
│       ├── liquidation.py
│       └── market.py
├── research/                # 研究分析模块
│   ├── __init__.py
│   ├── lead_lag/            # Lead-Lag 分析
│   │   ├── __init__.py
│   │   ├── correlation.py   # 相关性分析
│   │   └── visualization.py # 可视化
│   └── notebooks/           # Jupyter notebooks
│       └── lead_lag_analysis.ipynb
├── strategies/              # 策略模块
│   ├── __init__.py
│   ├── base.py              # 策略基类
│   ├── arbitrage/           # 套利策略
│   │   ├── __init__.py
│   │   └── cross_platform.py
│   └── backtest/            # 回测引擎
│       ├── __init__.py
│       └── engine.py
├── utils/                   # 工具模块
│   ├── __init__.py
│   ├── logger.py            # 统一日志工具
│   ├── retry.py             # 重试装饰器
│   ├── exceptions.py        # 自定义异常
│   └── metrics.py           # 性能指标计算
├── tests/                   # 测试模块
│   ├── __init__.py
│   ├── test_connectors/
│   ├── test_data/
│   └── test_strategies/
├── .gitignore
├── requirements.txt
├── README.md
└── main.py
```

## 3. API 对接规范（connectors 模块）

### 3.1 SDK 优先级
- **优先使用官方 Python SDK**
- **次选社区维护库**（GitHub stars > 1000 且活跃维护）
- **最后选择直接 REST API**

### 3.2 CN 地区特殊配置
- 所有 API 客户端必须支持代理配置
- 配置文件中必须包含 `proxy` 和 `use_testnet` 选项

### 3.3 配置管理

**config/api_keys.env**
```env
# Binance Future
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
BINANCE_USE_TESTNET=true

# Polymarket
POLYMARKET_PRIVATE_KEY=your_private_key_here
POLYMARKET_CHAIN_ID=137

# 代理配置 (CN 地区必需)
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890

# 数据库配置
DATABASE_URL=sqlite:///data/strategy_study.db

# 日志级别
LOG_LEVEL=INFO
```

**config/settings.py**
```python
from dotenv import load_dotenv
import os

load_dotenv('config/api_keys.env')

class Config:
    # Binance
    BINANCE_API_KEY = os.getenv('BINANCE_API_KEY')
    BINANCE_API_SECRET = os.getenv('BINANCE_API_SECRET')
    BINANCE_USE_TESTNET = os.getenv('BINANCE_USE_TESTNET', 'false').lower() == 'true'
    
    # Polymarket
    POLYMARKET_PRIVATE_KEY = os.getenv('POLYMARKET_PRIVATE_KEY')
    POLYMARKET_CHAIN_ID = int(os.getenv('POLYMARKET_CHAIN_ID', '137'))
    
    # 代理
    HTTP_PROXY = os.getenv('HTTP_PROXY')
    HTTPS_PROXY = os.getenv('HTTPS_PROXY')
    
    # 数据库
    DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///data/strategy_study.db')
    
    # 日志
    LOG_LEVEL = os.getenv('LOG_LEVEL', 'INFO')
```

### 3.4 基础连接器抽象类

**connectors/base.py**
```python
from abc import ABC, abstractmethod
from typing import Dict, Any, Optional
import logging

class BaseConnector(ABC):
    """API 连接器基类"""
    
    def __init__(self, api_key: str = None, api_secret: str = None,
                 proxy: Optional[Dict[str, str]] = None,
                 testnet: bool = False):
        self.api_key = api_key
        self.api_secret = api_secret
        self.proxy = proxy
        self.testnet = testnet
        self.logger = logging.getLogger(self.__class__.__name__)
        self._client = None
    
    @abstractmethod
    def connect(self) -> bool:
        """建立连接"""
        pass
    
    @abstractmethod
    def disconnect(self) -> bool:
        """断开连接"""
        pass
    
    @abstractmethod
    def test_connection(self) -> bool:
        """测试连接"""
        pass
    
    @abstractmethod
    def get_balance(self) -> Dict[str, Any]:
        """获取账户余额"""
        pass
    
    def __enter__(self):
        self.connect()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.disconnect()
```

## 4. Binance Future 对接规范

### 4.1 官方 SDK
使用官方库：`binance-futures-connector`

```bash
pip install binance-futures-connector
```

### 4.2 实现示例

**connectors/binance/future.py**
```python
from binance.um_futures import UMFutures
from binance.websocket.um_futures.websocket_client import UMFuturesWebsocketClient
from connectors.base import BaseConnector
from utils.retry import retry_on_network_error
from utils.exceptions import ConnectionError, APIError
from typing import Dict, Any, Optional, Callable
import logging

class BinanceFutureConnector(BaseConnector):
    """Binance Future API 连接器"""
    
    def __init__(self, api_key: str, api_secret: str,
                 proxy: Optional[Dict[str, str]] = None,
                 testnet: bool = False):
        super().__init__(api_key, api_secret, proxy, testnet)
        self.base_url = "https://testnet.binancefuture.com" if testnet else None
        self.ws_client = None
    
    def connect(self) -> bool:
        """建立连接"""
        try:
            self._client = UMFutures(
                key=self.api_key,
                secret=self.api_secret,
                base_url=self.base_url,
                proxies=self.proxy
            )
            self.logger.info("Binance Future 连接已建立")
            return True
        except Exception as e:
            self.logger.error(f"连接失败: {e}")
            raise ConnectionError(f"Binance Future 连接失败: {e}")
    
    def disconnect(self) -> bool:
        """断开连接"""
        if self.ws_client:
            self.ws_client.stop()
        self._client = None
        self.logger.info("Binance Future 连接已断开")
        return True
    
    @retry_on_network_error(max_retries=3, delay=1)
    def test_connection(self) -> bool:
        """测试连接"""
        try:
            self._client.ping()
            self.logger.info("连接测试成功")
            return True
        except Exception as e:
            self.logger.error(f"连接测试失败: {e}")
            return False
    
    @retry_on_network_error(max_retries=3, delay=1)
    def get_balance(self) -> Dict[str, Any]:
        """获取账户余额"""
        try:
            return self._client.balance()
        except Exception as e:
            self.logger.error(f"获取余额失败: {e}")
            raise APIError(f"获取余额失败: {e}")
    
    @retry_on_network_error(max_retries=3, delay=1)
    def get_liquidation_orders(self, symbol: str,
                              start_time: Optional[int] = None,
                              end_time: Optional[int] = None,
                              limit: int = 100) -> list:
        """
        获取强平订单数据（用于 lead-lag 分析）
        
        Args:
            symbol: 交易对，如 'BTCUSDT'
            start_time: 开始时间戳（毫秒）
            end_time: 结束时间戳（毫秒）
            limit: 返回数量限制
            
        Returns:
            强平订单列表
        """
        try:
            params = {'symbol': symbol, 'limit': limit}
            if start_time:
                params['startTime'] = start_time
            if end_time:
                params['endTime'] = end_time
            return self._client.force_orders(**params)
        except Exception as e:
            self.logger.error(f"获取强平数据失败: {e}")
            raise APIError(f"获取强平数据失败: {e}")
    
    def subscribe_liquidation_stream(self, symbol: str, callback: Callable) -> None:
        """
        订阅强平数据流
        
        Args:
            symbol: 交易对
            callback: 回调函数
        """
        try:
            self.ws_client = UMFuturesWebsocketClient()
            self.ws_client.force_order(symbol=symbol.lower(), callback=callback)
            self.logger.info(f"已订阅 {symbol} 强平数据流")
        except Exception as e:
            self.logger.error(f"订阅强平数据流失败: {e}")
            raise APIError(f"订阅强平数据流失败: {e}")
    
    @retry_on_network_error(max_retries=3, delay=1)
    def place_order(self, symbol: str, side: str, order_type: str,
                    quantity: float, **kwargs) -> Dict[str, Any]:
        """
        下单（用于套利策略）
        
        Args:
            symbol: 交易对
            side: BUY/SELL
            order_type: LIMIT/MARKET
            quantity: 数量
            **kwargs: 其他参数（price, timeInForce 等）
        """
        try:
            return self._client.new_order(
                symbol=symbol,
                side=side,
                type=order_type,
                quantity=quantity,
                **kwargs
            )
        except Exception as e:
            self.logger.error(f"下单失败: {e}")
            raise APIError(f"下单失败: {e}")
```

### 4.3 CN 地区注意事项
- 使用代理访问 Binance API
- 测试网地址：`https://testnet.binancefuture.com`
- 生产环境需要完成 KYC 认证

## 5. Polymarket 对接规范

### 5.1 官方 SDK
使用官方库：`py-clob-client`

```bash
pip install py-clob-client
```

### 5.2 实现示例

**connectors/polymarket/events.py**
```python
from py_clob_client.client import ClobClient
from py_clob_client.clob_types import OrderArgs, OrderType
from connectors.base import BaseConnector
from utils.retry import retry_on_network_error
from utils.exceptions import ConnectionError, APIError
from typing import Dict, Any, Optional, Callable
import logging

class PolymarketConnector(BaseConnector):
    """Polymarket 事件合约连接器"""
    
    def __init__(self, private_key: str,
                 proxy: Optional[Dict[str, str]] = None,
                 testnet: bool = False,
                 chain_id: int = 137):
        super().__init__(proxy=proxy, testnet=testnet)
        self.private_key = private_key
        self.chain_id = chain_id
        self.host = "https://clob.polymarket.com"
    
    def connect(self) -> bool:
        """建立连接"""
        try:
            self._client = ClobClient(
                host=self.host,
                key=self.private_key,
                chain_id=self.chain_id
            )
            self.logger.info("Polymarket 连接已建立")
            return True
        except Exception as e:
            self.logger.error(f"连接失败: {e}")
            raise ConnectionError(f"Polymarket 连接失败: {e}")
    
    def disconnect(self) -> bool:
        """断开连接"""
        self._client = None
        self.logger.info("Polymarket 连接已断开")
        return True
    
    @retry_on_network_error(max_retries=3, delay=1)
    def test_connection(self) -> bool:
        """测试连接"""
        try:
            self._client.get_markets()
            self.logger.info("连接测试成功")
            return True
        except Exception as e:
            self.logger.error(f"连接测试失败: {e}")
            return False
    
    @retry_on_network_error(max_retries=3, delay=1)
    def get_balance(self) -> Dict[str, Any]:
        """获取账户余额"""
        try:
            return self._client.get_balance()
        except Exception as e:
            self.logger.error(f"获取余额失败: {e}")
            raise APIError(f"获取余额失败: {e}")
    
    @retry_on_network_error(max_retries=3, delay=1)
    def get_markets(self, event_slug: Optional[str] = None) -> list:
        """
        获取市场/事件信息
        
        Args:
            event_slug: 事件标识符（可选）
            
        Returns:
            市场列表
        """
        try:
            markets = self._client.get_markets()
            if event_slug:
                return [m for m in markets if m.get('event_slug') == event_slug]
            return markets
        except Exception as e:
            self.logger.error(f"获取市场信息失败: {e}")
            raise APIError(f"获取市场信息失败: {e}")
    
    @retry_on_network_error(max_retries=3, delay=1)
    def get_market_prices(self, token_id: str,
                         start_time: Optional[int] = None,
                         end_time: Optional[int] = None) -> list:
        """
        获取市场价格历史（用于 lead-lag 分析）
        
        Args:
            token_id: Token ID
            start_time: 开始时间戳
            end_time: 结束时间戳
            
        Returns:
            价格历史列表
        """
        try:
            # 获取订单簿快照或历史数据
            orderbook = self._client.get_order_book(token_id)
            return orderbook
        except Exception as e:
            self.logger.error(f"获取价格历史失败: {e}")
            raise APIError(f"获取价格历史失败: {e}")
    
    @retry_on_network_error(max_retries=3, delay=1)
    def place_order(self, token_id: str, price: float, size: float, 
                   side: str, order_type: str = 'GTC') -> Dict[str, Any]:
        """
        下单（用于套利策略）
        
        Args:
            token_id: Token ID
            price: 价格
            size: 数量
            side: BUY/SELL
            order_type: GTC/FOK/IOC
            
        Returns:
            订单信息
        """
        try:
            order_args = OrderArgs(
                token_id=token_id,
                price=price,
                size=size,
                side=side,
                order_type=OrderType[order_type]
            )
            return self._client.create_order(order_args)
        except Exception as e:
            self.logger.error(f"下单失败: {e}")
            raise APIError(f"下单失败: {e}")
```

### 5.3 CN 地区注意事项
- Polymarket 基于 Polygon 区块链，需要代理访问
- 需要准备 USDC 作为交易资金
- 需要 Web3 钱包私钥进行签名

## 6. 工具模块规范

### 6.1 异常处理 (utils/exceptions.py)
```python
class APIBaseException(Exception):
    """API 异常基类"""
    pass

class ConnectionError(APIBaseException):
    """连接错误"""
    pass

class APIError(APIBaseException):
    """API 调用错误"""
    pass

class AuthenticationError(APIBaseException):
    """认证错误"""
    pass

class RateLimitError(APIBaseException):
    """限流错误"""
    pass

class InsufficientBalanceError(APIBaseException):
    """余额不足"""
    pass

class StrategyError(Exception):
    """策略执行错误"""
    pass
```

### 6.2 重试机制 (utils/retry.py)
```python
import time
import functools
from typing import Callable
import logging

def retry_on_network_error(max_retries: int = 3, delay: int = 1,
                          backoff: float = 2.0):
    """网络错误重试装饰器"""
    def decorator(func: Callable):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            logger = logging.getLogger(func.__module__)
            retries = 0
            current_delay = delay
            
            while retries < max_retries:
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    retries += 1
                    if retries >= max_retries:
                        logger.error(f"{func.__name__} 重试 {max_retries} 次后仍失败: {e}")
                        raise
                    
                    logger.warning(f"{func.__name__} 失败，{current_delay}秒后重试 ({retries}/{max_retries}): {e}")
                    time.sleep(current_delay)
                    current_delay *= backoff
        
        return wrapper
    return decorator
```

### 6.3 日志配置 (utils/logger.py)
```python
import logging
import sys
from config.settings import Config

def setup_logger(name: str = None) -> logging.Logger:
    """配置日志"""
    logger = logging.getLogger(name)
    logger.setLevel(getattr(logging, Config.LOG_LEVEL))
    
    # 控制台处理器
    console_handler = logging.StreamHandler(sys.stdout)
    console_handler.setLevel(logging.DEBUG)
    
    # 格式化
    formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    console_handler.setFormatter(formatter)
    
    logger.addHandler(console_handler)
    return logger
```

## 7. 依赖管理

### 7.1 requirements.txt
```txt
# API 连接器
binance-futures-connector>=4.0.0
py-clob-client>=0.20.0

# 数据处理
pandas>=2.0.0
numpy>=1.24.0
sqlalchemy>=2.0.0

# 统计分析
scipy>=1.10.0
statsmodels>=0.14.0

# 可视化
matplotlib>=3.7.0
seaborn>=0.12.0

# Web3
web3>=6.0.0

# 工具库
python-dotenv>=1.0.0
requests>=2.31.0

# Jupyter
jupyter>=1.0.0
ipykernel>=6.25.0

# 测试
pytest>=7.4.0
pytest-cov>=4.1.0
```

## 8. 安全规范

### 8.1 API 密钥管理
- 永远不要将 API 密钥硬编码
- 永远不要将 `api_keys.env` 提交到 git

### 8.2 .gitignore
```
# 环境变量
config/api_keys.env
*.env
.env

# 数据库
data/*.db
*.sqlite

# Jupyter
research/notebooks/.ipynb_checkpoints/
.ipynb_checkpoints/

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
dist/
*.egg-info/

# IDE
.idea/
.vscode/
*.swp
*.swo
```

## 9. 使用示例

### 9.1 Binance Future 使用
```python
from connectors.binance.future import BinanceFutureConnector
from config.settings import Config

# 使用上下文管理器
with BinanceFutureConnector(
    api_key=Config.BINANCE_API_KEY,
    api_secret=Config.BINANCE_API_SECRET,
    proxy={'http': Config.HTTP_PROXY, 'https': Config.HTTPS_PROXY},
    testnet=True
) as connector:
    # 测试连接
    connector.test_connection()
    
    # 获取强平数据
    liquidations = connector.get_liquidation_orders(
        symbol='BTCUSDT',
        limit=100
    )
    print(f"获取到 {len(liquidations)} 条强平记录")
```

### 9.2 Polymarket 使用
```python
from connectors.polymarket.events import PolymarketConnector
from config.settings import Config

with PolymarketConnector(
    private_key=Config.POLYMARKET_PRIVATE_KEY,
    proxy={'http': Config.HTTP_PROXY, 'https': Config.HTTPS_PROXY},
    chain_id=Config.POLYMARKET_CHAIN_ID
) as connector:
    # 获取市场
    markets = connector.get_markets()
    print(f"获取到 {len(markets)} 个市场")
    
    # 获取特定市场价格
    if markets:
        token_id = markets[0]['token_id']
        prices = connector.get_market_prices(token_id)
```

## 10. 后续集成新 API 的流程

1. **调研阶段**
   - 确认官方 Python SDK
   - 查看 API 文档和限流规则
   - 确认 CN 地区访问方式

2. **实现阶段**
   - 在 `connectors/` 下创建新目录
   - 继承 `BaseConnector` 实现连接器
   - 在 `config/` 添加配置
   - 在 `requirements.txt` 添加依赖

3. **测试阶段**
   - 编写单元测试
   - 测试网环境验证

4. **文档阶段**
   - 更新本规范文档
   - 添加使用示例

---

**版本**: 1.0.0  
**最后更新**: 2026-02-11  
**维护者**: Strategy Study Team
